Reload the standby module:

reload module 6

Verify the module has booted up and healthy:

show system redundancy status

BP-L08DC-N7K-01# show system redundancy status
Redundancy mode
---------------
      administrative:   HA
         operational:   HA

This supervisor (sup-5)
-----------------------
    Redundancy state:   Active
    Supervisor state:   Active
      Internal state:   Active with HA standby

Other supervisor (sup-6)
------------------------
    Redundancy state:   Standby
    Supervisor state:   HA standby
      Internal state:   HA standby



If all ok make standby module the active one. The old primary doesn't reboot, by takes a while to sync, going through
a few states such as 'at BIOS', 'initializing' and 'HA synchronization in progress'.

system switchover

Wait until the system reports healthy:

show system redundancy status

Once its healthy reload module 5:

reload module 5

Wait until all is healthy

BP-L08DC-N7K-01# show system redundancy status 
Redundancy mode
---------------
      administrative:   HA
         operational:   Warm

This supervisor (sup-6)
-----------------------
    Redundancy state:   Active
    Supervisor state:   Active
      Internal state:   Active with HA standby

Other supervisor (sup-5)
------------------------
    Redundancy state:   Standby
    Supervisor state:   HA standby
      Internal state:   HA synchronization in progress

BP-L08DC-N7K-01# show system redundancy status 
Redundancy mode
---------------
      administrative:   HA
         operational:   HA

This supervisor (sup-6)
-----------------------
    Redundancy state:   Active
    Supervisor state:   Active
      Internal state:   Active with HA standby

Other supervisor (sup-5)
------------------------
    Redundancy state:   Standby
    Supervisor state:   HA standby
      Internal state:   HA standby



Fail back:

system switchover

Wait for it to return to normal state.
