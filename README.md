# VMware Guest Disk Capacity for Splunk

**Download:** [vmware-guest-disk-capacity-for-splunk_110.tgz](https://github.com/zmour/vmware_guest_disk_capacity_for_splunk/releases/latest)

Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

The Splunk VMware add-ons report datastore usage, but a VM can fill its C:\ or / long before the datastore is full. With *VMware Guest Disk Capacity Add-on for Splunk* (vCenter REST API, VMware Tools), this app shows every guest partition, its fill rate, a linear forecast of the days left before it is full and the VMs for which vCenter has no guest data (Tools not running).

## Installation
Install from Splunkbase (or *Apps > Install app from file*) on the search head. The app works right after installation: there is nothing to configure, every page detects the data it needs.

Splunk Enterprise 9.2+ or Splunk Cloud. Data from *VMware Guest Disk Capacity Add-on for Splunk* (`sourcetype=vmware:guest:filesystem`), in any index: the app searches every index you can read, nothing to configure.

## Pages
- **Overview**: KPIs, 3D flow map vCenter → hosts → VMs
- **Forecast**: days left before each partition is full
- **Partitions**: every guest partition with filters
- **Coverage**: VMs without guest data and how to fix it

## How to use it
1. Install *VMware Guest Disk Capacity Add-on for Splunk*, add a read-only vCenter account and a *Guest filesystems* input.
2. After the first hour the overview fills in; the forecast needs 3 days of history and is reliable after 14.
3. Enable the two alerts (disabled by default) and add ServiceNow, e-mail or Teams actions.
4. Open *Coverage* to fix the VMs without guest data.

### Alerting
Every alert ships **disabled**. Open *Settings > Searches, reports, and alerts*, enable the ones you need and add actions:
- **Email**: built in, set the recipients.
- **Microsoft Teams**: use the built-in *Webhook* action with a Teams workflow URL.
- **ServiceNow event or incident**: install the *Splunk Add-on for ServiceNow* and add its *ServiceNow Event Integration* or *ServiceNow Incident Integration* action.

### Requirements and compatibility
Splunk Enterprise 9.2+ and Splunk Cloud Platform. The 3D flow map panel needs Dashboard Studio support for custom visualizations (Splunk Cloud 10.1.2507+ / Enterprise 10.2+); on older versions only that panel stays empty.

### Support
Developer supported. Contact: ali.zemour@gmail.com

## Third-party software
three.js (MIT), see LICENSES/three.js-LICENSE.txt.

## Release notes

### 1.1.0
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
