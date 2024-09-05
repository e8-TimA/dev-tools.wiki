# Creating a new Encompass System
If you want to create a new encompass system to work in (I.E. test and whatnot), you can do that through creating an entry in the [Encompass Systems](https://encompasstech.com/Home?DashboardID=100100&TableName=EncompassSystems) table dashboard.

## Steps
1. Navigate to the [Encompass Systems](https://encompasstech.com/Home?DashboardID=100100&TableName=EncompassSystems) table dashboard
2. Click “Add Encompass System” button in header
3. Fill out the information on the page
> * `Encompass Id`: the site name to use
> * `Source Database`: where you want the data to originate from
> * `Time Expiration`: When the system expires (usually 1-2 months after creation for release life cycles)
> * `Upgrade to ECP version`: To setup what version it will be created on
4. Once this has been set, it will take 1-2 hours to create this, and you'll know it's done when the `status` is set to `Finished`

***

# Upgrading an existing Encompass System
Upgrades are an “opt-in” situation for users, but we only support the last 2 releases from the current release (i.e. 24.08 and 24.09 if working on 24.10). This makes it so no customers are using a way too old version.

There are 2 ways to upgrade a system:
1. Within the "Manage Upgrades" dashboard for your system, and selecting which Saturday of the month to update the system on
2. Through the [Encompass Systems](https://encompasstech.com/Home?DashboardID=100100&TableName=EncompassSystems) table dashboard

## Steps (Manual)
1. Navigate to the [Encompass Systems](https://encompasstech.com/Home?DashboardID=100100&TableName=EncompassSystems) dashboard
2. Search and find the system record to update
3. Edit the record, and change the `Upgrade to ECP version` value to a higher release value

***
