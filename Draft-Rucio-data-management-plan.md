A description of how we manage, in Rucio, the data stored on disk at: https://twiki.cern.ch/twiki/bin/view/CMS/DMWMPG_Namespace

## Accounts

Each account would be given a quota at each RSE. Some accounts will be used to produce new data, others for replicas of existing data.

**unified** (or another name) Used for transient data placement transfers for processing. 

**tier0** data produced by the Tier0

**production** data and replicas produced by the production system 

**crab** for replicas to be staged from tape by CRAB

**user.[jdoe]** data produced by users

**group.[physics]** replicas of existing datasets to be stored at particular RSEs

**manager.[T2_XX_Yyyy]** associated with an account at a particular RSE (effectively local quotas)

## Meta-data

DIDs in Rucio have a wide array of attached metadata. We propose to use the following fields for these purposes

### Scope

In Rucio, only the pair of scope and name are required to be unique. Because of the way we want to map scope to the upper level of the CMS LFN namespace, we will need to enforce scope/LFN allowed pairings

**cms:** This will be the default scope for CMS and will allow data to be stored into the following LFN prefixes:  

1. /store/data/	
1. /store/hidata/
1. /store/mc/	
1. /store/himc/	
1. /store/relval/	
1. /store/hirelval/	
1. /store/express/	
1. /store/results/	
1. /store/backfill/
1. /store/generator/

**test:** Data use for tests, including load tests
1. /store/test/ (Note this same PFN space may be accessible with test RSEs)

**user.[jdoe]:** A scope for each user. This will automatically be filled from CRIC. Prefixing with "user." is necessary to keep users from overlapping with other groups, central accounts, etc.
1. /store/user/[jdoe]/
1. /store/temp/user/[jdoe] (these data can be registered on special RSEs where LFN and PFN are both specified. The LFN will be of the first form, the PFN will correspond to the /temp/ part of the LFN space)

**group.[name]:** Similar to user, but for groups
1. /store/group/[name]/

**unmerged:** A special scope in which unmerged data can be stored and tracked until it is merged. These data can be deleted without storing the metadata into the archive. 
1. /store/unmerged/

### Other metadata


**name:** This will be the dataset (Rucio container), block (Rucio dataset), or LFN name

**events:** We can set this. Not sure what it would be used for

**project:** Unsure what we'd use this for (workflow? 50 characters)

**datatype:** Propose we use this for the data tier (GEN, MINIAOD, RAW)

**run_number:** Can be only one, not useful for most data

**stream_name:** Or is this the data tier? Or the workflow name (limit of 70 characters)

**prod_step:** The name of the WMAgent step which made the data

**version:** We could use this

**campaign:** The campaign we used

**task_id:** integer, workload management ID?

**phys_group:** is there a use for this, maybe passed from MCM? 
   

## Subscriptions