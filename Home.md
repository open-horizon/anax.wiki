# Horizon - Anax

Horizon enables a "Programmable Edge" for Analytics and Cognitive Applications. See http://bluehorizon.network/ for more information. Anax is the core component of horizon, running on each system participating in horizon. This wiki page provides information on using specific aspects of anax.

## APIs

Anax can run in 2 modes, or both at the same time, and there is an API for each:
* [Edge Device API](https://github.com/open-horizon/anax/blob/master/doc/api.md)
* [Agreement Bot API](https://github.com/open-horizon/anax/blob/master/doc/agreement_bo_api.md) (coming soon)

## Managed Workloads

Horizon manages the lifecycle, connectivity, and resource caps of workloads (user-written docker containers) it launches on edge devices. Some details:
* [Horizon Managed Workload Detail](https://github.com/open-horizon/anax/blob/master/doc/managed_workloads.md)
* Workload version rollback (documentation to be added)

## Overriding the Edge Device ID

The device id is the unique identifier of the edge device that is normally generated automatically by horizon (from, for example, the machine serial number). There are a few specific circumstances in which is it useful for the edge device owner to be able to override the generation of the device id:
* See [How to Manually Change the Device ID](https://github.com/open-horizon/bluehorizon-snap/issues/48) (this information will move)

## Importing/Exporting Ethereum Credentials

Ethereum is the default blockchain used by horizon to record agreements between producers (edge devices) and consumers (agreement bots). By default a new set of ethereum credentials is automatically created for each edge device. But if currency will ultimately be exchanged for data produced (via horizon metering - see next section), it can be useful for a data producer to use the same ethereum credentials on all of the edge devices he/she owns. This can be accomplished by letting horizon create the ethereum credentials on the first edge device and then export/import them to all of the other edge devices:
* [Export/Capture Ethereum Credentials](https://github.com/open-horizon/anax/blob/master/distribution/scripts/anax/ethcap.sh)
* [Import/Restore Ethereum Credentials](https://github.com/open-horizon/anax/blob/master/distribution/scripts/anax/ethrestore.sh)