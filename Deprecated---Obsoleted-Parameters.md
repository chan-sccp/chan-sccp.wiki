## Deprecated Parameters
This table contains the sccp.conf parameters that are being deprecated, but are still functional for the moment:

parameter                  | section   | moved to section | renamed by        | will become obsolete at
-------------------------- | --------- | ---------------- | ----------------- | -----------------------
directed_pickup_modeanswer | general   | -                | pickup_modeanswer | 2019/Nov/01
disallow                   | device    | line             | -                 | 2019/Dec/01
allow                      | device    | line             | -                 | 2019/Dec/01
directed_pickup            | device    | line             | -                 | 2019/Nov/01
directed_pickup_context    | device    | line             | -                 | 2019/Nov/01
directed_pickup_modeanswer | device    | line             | pickup_modeanswer | 2019/Nov/01

## Obsolete Parameters
This table contains the sccp.conf parameters that are not longer in use:

parameter                  | section   | replaced by  | comment
-------------------------- | --------- | ------------ | ------------
trustphoneip               | general   | -            | auto detected
dnd                        | general   | dndFeature   | -
protocolversion            | general   | -            | auto detected
dnd                        | device    | dndFeature   | -
dtmfmode                   | device    | -            | related to force_dtmf but not the same
trustphoneip               | device    | -            | auto detected
callerid                   | line      | cid_num & cid_name | -



