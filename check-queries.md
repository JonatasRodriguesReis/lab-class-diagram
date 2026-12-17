1 - a features collection has:
{
\_type: "CscFeature"
featureName:
versionInfos:{
osVersionName: "",
apDataType: "",
active: true/false
inactiveAt: date
}
}

    I need to check if the features of oldOsVersion are present for the new OsVersion.
    The features collection is huge and I need a script in mongodb NoSqlBooster to check if the features in old OS are in the new OS.
    create a script to check it based on that structure.

    ```
        //db = db.getSiblingDB("yourDatabase");

        const OLD_OS = "oldOsVersionName";
        const NEW_OS = "newOsVersionName";

        const filter = {
        _type: "CscFeature",
        $and: [
            { "versionInfos.osVersionName": OLD_OS },
            { "versionInfos.osVersionName": { $ne: NEW_OS } }
        ]
        };

        print("Missing in new OS: " + db.features.countDocuments(filter));
        db.features.find(filter, { _id: 0, featureName: 1 }).sort({ featureName: 1 });

        //{ versionInfos: { $elemMatch: { osVersionName: OLD_OS, active: true } } }
    ```

2 - Update CFS

customerFeatureSpecs(cfs) schema:
{
specId: "", versionInfos: {osVersionName, latestCfss: {specId, osVersionName, revision, latestRevision}}
}

customerFeatureSpecSnapshots(cfss) schema:
{ specId, osVersionName, revision, latestRevision, featureValues:{featureName, featureValue} }

2.1 Write a script that will must check if all the customerFeatureSpecs present in the oldOs are present for the new OS by checking if the versionInfos has a object for the new osVersionName and a latestCfss (customerFeatureSpecSnaphots).

2.2 Also it should check for each CFS, if the cfss (customerFeatureSpecSnapshot) exist for the new OS (so it should get based on cfss.specId = cfs.specId and osVersionName=newOs and it must only be one cfss with the revision=1 and latestRevision=true). Then it should check for each cfss has all the featureValues{featureName, featureValue} defined. It should check by getting all the features (CscFeature and CarrierFeature) present in the newOs and check for each feature if the featureValue came from the same feature present in the latestCfss of the oldVersion(because it must copy the featureValue from the latestCfss of the oldOs)

Those scripts for cfs and cfss should be maybe by page because there are huge number of cfs and cfss. Cfss is greater and bigger thatn cfs.

Version 1:

```
const OLD_OS = "oldOsVersionName";
const NEW_OS = "newOsVersionName";
const cfsColl = db.getCollection("customerFeatureSpecs");
const cfssColl = db.getCollection("customerFeatureSpecSnapshots");

// 2.1 - CFS on old OS without a new OS versionInfo with latestCfss
const missing = cfsColl.find({ $and: [
  { "versionInfos.osVersionName": OLD_OS },
  { versionInfos: { $not: { $elemMatch: { osVersionName: NEW_OS, latestCfss: { $ne: null } } } } }
]}, { _id: 0, specId: 1 }).toArray();
print("2.1 CFS missing for new OS: " + missing.length);
printjson(missing);

// 2.2 - new OS cfss must be unique (rev 1, latest) and have values copied from old latest cfss
const features = db.features.distinct("featureName", {
  _type: { $in: ["CscFeature", "CarrierFeature"] },
  "versionInfos.osVersionName": NEW_OS
});
const toMap = s => Object.fromEntries(((s && s.featureValues) || [])
  .map(f => [f.featureName, JSON.stringify(f.featureValue)]));

let errors = 0;
cfsColl.find({ "versionInfos.osVersionName": OLD_OS }, { specId: 1 }).forEach(({ specId }) => {
  const newCfss = cfssColl.find({ specId, osVersionName: NEW_OS }).toArray();
  if (newCfss.length !== 1 || newCfss[0].revision != 1 || newCfss[0].latestRevision !== true) {
    errors++;
    return print(`${specId}: expected 1 new cfss (rev=1, latest), found ${newCfss.length}`);
  }
  const oldVals = toMap(cfssColl.findOne({ specId, osVersionName: OLD_OS, latestRevision: true }));
  const newVals = toMap(newCfss[0]);
  features.forEach(name => {
    if (!(name in newVals)) { errors++; print(`${specId}: missing ${name}`); }
    else if (name in oldVals && oldVals[name] !== newVals[name]) {
      errors++; print(`${specId}: ${name} old=${oldVals[name]} new=${newVals[name]}`);
    }
  });
});
print("2.2 errors: " + errors);

```

Performance: The script runs fine without indexes, but on collections this size it will be slow. These indexes help a lot: customerFeatureSpecSnapshots { specId: 1, osVersionName: 1 }, customerFeatureSpecs { "versionInfos.osVersionName": 1, \_id: 1 }, and features { "versionInfos.osVersionName": 1 }. Creating an index is a write, so check with whoever owns the database first. Run the whole script with F5. The progress lines and the final stats and issues appear in the Console tab

Version 2:

```
// db = db.getSiblingDB("yourDatabase");
const OLD_OS = "oldOsVersionName";
const NEW_OS = "newOsVersionName";
const PAGE_SIZE = 200;      // CFS per page; lower it if featureValues are very large
const MAX_ISSUES = 1000;    // cap on detailed issues kept in memory

const cfsColl = db.getCollection("customerFeatureSpecs");
const cfssColl = db.getCollection("customerFeatureSpecSnapshots");

// ---------- 2.1: CFS on old OS without a new OS versionInfo + latestCfss ----------
const missingCfsFilter = {
  $and: [
    { versionInfos: { $elemMatch: { osVersionName: OLD_OS } } },
    { versionInfos: { $not: { $elemMatch: { osVersionName: NEW_OS, latestCfss: { $ne: null } } } } }
  ]
};
print("2.1 CFS missing for new OS: " + cfsColl.countDocuments(missingCfsFilter));
printjson(cfsColl.find(missingCfsFilter, { _id: 0, specId: 1 }).limit(100).toArray());

// ---------- 2.2: new OS cfss checks ----------
const newFeatures = db.features.distinct("featureName", {
  _type: { $in: ["CscFeature", "CarrierFeature"] },
  "versionInfos.osVersionName": NEW_OS
});
print("Features in new OS: " + newFeatures.length);

const asArray = v => Array.isArray(v) ? v : (v ? [v] : []);
const valuesMap = s => new Map(asArray(s && s.featureValues).map(f => [f.featureName, f.featureValue]));
const same = (a, b) => JSON.stringify(a) === JSON.stringify(b);

const stats = { cfsChecked: 0, badNewCfss: 0, noOldCfss: 0, missingValues: 0, wrongValues: 0 };
const issues = [];
const report = (specId, problem, extra = {}) => {
  if (issues.length < MAX_ISSUES) issues.push({ specId, problem, ...extra });
};

let lastId = null;
while (true) {
  const q = { "versionInfos.osVersionName": OLD_OS };
  if (lastId) q._id = { $gt: lastId };
  const page = cfsColl.find(q, { specId: 1 }).sort({ _id: 1 }).limit(PAGE_SIZE).toArray();
  if (!page.length) break;
  lastId = page[page.length - 1]._id;
  const specIds = page.map(c => c.specId);

  const oldBySpec = new Map();
  cfssColl.find({ specId: { $in: specIds }, osVersionName: OLD_OS, latestRevision: true })
    .forEach(s => oldBySpec.set(s.specId, s));

  const newBySpec = new Map();
  cfssColl.find({ specId: { $in: specIds }, osVersionName: NEW_OS }).forEach(s => {
    if (!newBySpec.has(s.specId)) newBySpec.set(s.specId, []);
    newBySpec.get(s.specId).push(s);
  });

  for (const { specId } of page) {
    stats.cfsChecked++;
    const newList = newBySpec.get(specId) || [];
    const valid = newList.filter(s => Number(s.revision) === 1 && s.latestRevision === true);
    if (newList.length !== 1 || valid.length !== 1) {
      stats.badNewCfss++;
      report(specId, "new OS must have exactly one cfss (revision=1, latestRevision=true)",
        { found: newList.map(s => ({ revision: s.revision, latestRevision: s.latestRevision })) });
      continue;
    }

    const oldCfss = oldBySpec.get(specId);
    if (!oldCfss) { stats.noOldCfss++; report(specId, "no latest cfss on old OS"); }
    const oldValues = valuesMap(oldCfss);
    const newValues = valuesMap(valid[0]);

    for (const name of newFeatures) {
      if (!newValues.has(name)) {
        stats.missingValues++;
        report(specId, "featureValue missing in new cfss", { featureName: name });
      } else if (oldValues.has(name) && !same(oldValues.get(name), newValues.get(name))) {
        stats.wrongValues++;
        report(specId, "featureValue differs from old latest cfss",
          { featureName: name, old: oldValues.get(name), new: newValues.get(name) });
      }
    }
  }
  print(`checked ${stats.cfsChecked} CFS...`);
}

printjson(stats);
printjson(issues);
```

Queries go one CFS at a time. Each CFS gets its own two snapshot lookups instead of batched $in lookups. That makes the script easier to read but slower overall, so an index on customerFeatureSpecSnapshots { specId: 1, osVersionName: 1 } matters a lot here.

Script 3
defaultCarrierFeatureSpecs(dcfs) schema:{
carrierId, specId, customer, osVersionName
}

    defaultCarrierFeatureSpecSnapshot (dcfs snapshot or dcfss) schema:{
        specid, osVersionName, revision, featureValues, latestRevision
    }


    Get all the CarrierFeatures present in the newOs.

3.1 It must get all the dcfs from the old Os and check if the correspondent dcfs for the new os exist by getting the dcfs for new os by old dcfs carrierId, customer.buyerId and new Os version.
3.2 now it must check for each old dcfs, get the latest dcfs snapshot and its featureValues and filter by the carrifeature values got at the begginer that are present in the newOs. Also for the equivalent dcfs in the newOS, it also should get the latest dcfs snapshot. Then check if all the featureValues of the dcfs snapshot of the new OS has all the feautes present the CarrierFeatures list got at the begginer and their values are equal to the correspondent featureValue of the old dcfs snapshot.

this script should be have pagination because dcfs and dcfs snapshot are big.

Version 1

```
// db = db.getSiblingDB("yourDatabase");
const OLD_OS = "oldOsVersionName";
const NEW_OS = "newOsVersionName";
const PAGE_SIZE = 500;

const dcfsColl = db.getCollection("defaultCarrierFeatureSpecs");
const dcfssColl = db.getCollection("defaultCarrierFeatureSpecSnapshots");

// CarrierFeatures present in the new OS
const carrierFeatures = db.features.distinct("featureName", {
  _type: "CarrierFeature",
  "versionInfos.osVersionName": NEW_OS
});
print("CarrierFeatures in new OS: " + carrierFeatures.length);

// key that links an old dcfs to its new OS equivalent
const keyOf = d => `${d.carrierId}|${d.customer && d.customer.buyerId}`;

// latest snapshot of each specId -> { featureName: value } (only new OS CarrierFeatures)
function latestValues(specIds) {
  const result = {};
  dcfssColl.aggregate([
    { $match: { specId: { $in: specIds }, latestRevision: true } },
    { $project: { specId: 1, featureValues: { $filter: {
        input: "$featureValues", cond: { $in: ["$$this.featureName", carrierFeatures] }
    } } } }
  ]).forEach(s => {
    result[s.specId] = {};
    (s.featureValues || []).forEach(f => result[s.specId][f.featureName] = JSON.stringify(f.featureValue));
  });
  return result;
}

const errors = { missingNewDcfs: 0, missingSnapshot: 0, missingValue: 0, differentValue: 0 };
const fields = { carrierId: 1, "customer.buyerId": 1, specId: 1 };
let lastId = null, checked = 0;

while (true) {
  // page of old OS dcfs
  const query = lastId ? { osVersionName: OLD_OS, _id: { $gt: lastId } } : { osVersionName: OLD_OS };
  const oldPage = dcfsColl.find(query, fields).sort({ _id: 1 }).limit(PAGE_SIZE).toArray();
  if (oldPage.length === 0) break;
  lastId = oldPage[oldPage.length - 1]._id;

  // 3.1 - equivalent dcfs on the new OS (same carrierId + customer.buyerId)
  const newByKey = {};
  dcfsColl.find({ osVersionName: NEW_OS, carrierId: { $in: oldPage.map(d => d.carrierId) } }, fields)
    .forEach(d => newByKey[keyOf(d)] = d);

  // 3.2 - latest snapshots of old and new dcfs in one query
  const specIds = oldPage.map(d => d.specId).concat(Object.values(newByKey).map(d => d.specId));
  const values = latestValues(specIds);

  oldPage.forEach(oldDcfs => {
    checked++;
    const key = keyOf(oldDcfs);
    const newDcfs = newByKey[key];
    if (!newDcfs) {
      errors.missingNewDcfs++;
      return print(`${key}: no dcfs on new OS`);
    }

    const oldVals = values[oldDcfs.specId];
    const newVals = values[newDcfs.specId];
    if (!oldVals || !newVals) {
      errors.missingSnapshot++;
      return print(`${key}: no latest snapshot on ${!oldVals ? "old" : "new"} OS`);
    }

    carrierFeatures.forEach(name => {
      if (!(name in newVals)) {
        errors.missingValue++;
        print(`${key}: missing ${name}`);
      } else if (name in oldVals && oldVals[name] !== newVals[name]) {
        errors.differentValue++;
        print(`${key}: ${name} old=${oldVals[name]} new=${newVals[name]}`);
      }
    });
  });
  print(`checked ${checked} dcfs...`);
}

printjson(errors);
```

Indexes that keep it fast:

defaultCarrierFeatureSpecs { osVersionName: 1, \_id: 1 }, used for paging.
defaultCarrierFeatureSpecs { osVersionName: 1, carrierId: 1 }, used for check 3.1.
defaultCarrierFeatureSpecSnapshots { specId: 1, latestRevision: 1 }, used for check 3.2.

Version 2:

```
// db = db.getSiblingDB("yourDatabase");
const OLD_OS = "oldOsVersionName";
const NEW_OS = "newOsVersionName";

const dcfsColl = db.getCollection("defaultCarrierFeatureSpecs");
const snapshotColl = db.getCollection("defaultCarrierFeatureSpecSnapshots");

// 1. All CarrierFeatures present in the new OS
const carrierFeatures = db.features.distinct("featureName", {
  _type: "CarrierFeature",
  "versionInfos.osVersionName": NEW_OS
});

// Get the latest snapshot of a spec as { featureName: value }
function getLatestValues(specId) {
  const snapshot = snapshotColl.findOne(
    { specId: specId, latestRevision: true },
    { featureValues: 1 }
  );
  if (!snapshot) return null;

  const values = {};
  (snapshot.featureValues || []).forEach(f => {
    values[f.featureName] = JSON.stringify(f.featureValue);
  });
  return values;
}

let errors = 0;

// 2. Go through every dcfs of the old OS
dcfsColl.find({ osVersionName: OLD_OS }).forEach(oldDcfs => {
  const label = `carrier=${oldDcfs.carrierId} buyer=${oldDcfs.customer.buyerId}`;

  // 3.1 - Find the equivalent dcfs on the new OS
  const newDcfs = dcfsColl.findOne({
    osVersionName: NEW_OS,
    carrierId: oldDcfs.carrierId,
    "customer.buyerId": oldDcfs.customer.buyerId
  });
  if (!newDcfs) {
    errors++;
    print(`${label}: dcfs not found on new OS`);
    return;
  }

  // 3.2 - Compare the latest snapshots
  const oldValues = getLatestValues(oldDcfs.specId);
  const newValues = getLatestValues(newDcfs.specId);
  if (!oldValues || !newValues) {
    errors++;
    print(`${label}: latest snapshot not found`);
    return;
  }

  carrierFeatures.forEach(name => {
    if (!(name in newValues)) {
      errors++;
      print(`${label}: feature ${name} missing in new snapshot`);
    } else if (name in oldValues && oldValues[name] !== newValues[name]) {
      errors++;
      print(`${label}: feature ${name} old=${oldValues[name]} new=${newValues[name]}`);
    }
  });
});

print("Total errors: " + errors);
```

Tradeoff compared to the previous version: This one is easier to read but makes three small queries per DCFS instead of three per page. That's still fast as long as these indexes exist:

defaultCarrierFeatureSpecs { osVersionName: 1, carrierId: 1, "customer.buyerId": 1 }
defaultCarrierFeatureSpecSnapshots { specId: 1, latestRevision: 1 }
Without them, every lookup scans the whole collection and the script will be very slow.

Scripts with only coundDocuments:

// db = db.getSiblingDB("yourDatabase");
const OLD_OS = "oldOsVersionName";
const NEW_OS = "newOsVersionName";

const features = db.getCollection("features");
const cfs = db.getCollection("customerFeatureSpecs");
const cfss = db.getCollection("customerFeatureSpecSnapshots");
const dcfs = db.getCollection("defaultCarrierFeatureSpecs");
const dcfss = db.getCollection("defaultCarrierFeatureSpecSnapshots");

// Prints old vs new count and whether they match
function compare(label, oldCount, newCount) {
const status = oldCount === newCount ? "OK" : "DIFFERENT";
print(`${status} | ${label} | old=${oldCount} new=${newCount}`);
}

// Script 1 - features
compare("CscFeature",
features.countDocuments({ \_type: "CscFeature", "versionInfos.osVersionName": OLD_OS }),
features.countDocuments({ \_type: "CscFeature", "versionInfos.osVersionName": NEW_OS }));

compare("CarrierFeature",
features.countDocuments({ \_type: "CarrierFeature", "versionInfos.osVersionName": OLD_OS }),
features.countDocuments({ \_type: "CarrierFeature", "versionInfos.osVersionName": NEW_OS }));

// Script 2 - CFS and CFSS
compare("CFS with latestCfss",
cfs.countDocuments({ versionInfos: { $elemMatch: { osVersionName: OLD_OS, latestCfss: { $ne: null } } } }),
cfs.countDocuments({ versionInfos: { $elemMatch: { osVersionName: NEW_OS, latestCfss: { $ne: null } } } }));

compare("CFSS latest revision",
cfss.countDocuments({ osVersionName: OLD_OS, latestRevision: true }),
cfss.countDocuments({ osVersionName: NEW_OS, latestRevision: true }));

compare("New CFSS: all vs revision=1 + latest (must be equal)",
cfss.countDocuments({ osVersionName: NEW_OS }),
cfss.countDocuments({ osVersionName: NEW_OS, revision: 1, latestRevision: true }));

// Script 3 - DCFS and DCFSS
compare("DCFS",
dcfs.countDocuments({ osVersionName: OLD_OS }),
dcfs.countDocuments({ osVersionName: NEW_OS }));

compare("DCFSS latest revision",
dcfss.countDocuments({ osVersionName: OLD_OS, latestRevision: true }),
dcfss.countDocuments({ osVersionName: NEW_OS, latestRevision: true }));
