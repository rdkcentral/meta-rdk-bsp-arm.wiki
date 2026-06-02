## ModemManager supported modems (Quectel etc.)

The following commands assumed that cabled WAN interfaces (Ethernet or SFP) have been disconnected.

Use the following commands to enable the cellular modem interface

```
# If dmcli indicates a different APN in use, you may need to
# change the APN in PSM first and reboot
psmcli set dmsb.cellularmanager.profile.default.apn internet

dmcli eRT setv Device.Cellular.X_RDK_Enable bool TRUE
dmcli eRT setv Device.X_RDK_WanManager.Interface.1.Selection.Enable bool false
dmcli eRT setv Device.X_RDK_WanManager.Interface.2.Selection.Enable bool true
dmcli eRT setv Device.X_RDK_WanManager.Interface.2.ConfigureWanEnable bool true

# You may need to use this command if the other WAN interfaces have been connected before
dmcli eRT setv Device.X_RDK_WanManager.Group.1.ResetSelectedInterface bool true
```

You can check cellular modem information with:
```
dmcli eRT getv Device.Cellular.
```

```
CR component name is: eRT.com.cisco.spvtg.ccsp.CR
subsystem_prefix eRT.
Execution succeed.
Parameter    1 name: Device.Cellular.X_RDK_Enable
               type:       bool,    value: true
Parameter    2 name: Device.Cellular.X_RDK_Status
               type:     string,    value: CONNECTED
Parameter    3 name: Device.Cellular.X_RDK_Model
               type:     string,    value: RM520N-GL
Parameter    4 name: Device.Cellular.X_RDK_HardwareRevision
               type:     string,    value: 20000
Parameter    5 name: Device.Cellular.X_RDK_Vendor
               type:     string,    value: Quectel
Parameter    6 name: Device.Cellular.X_RDK_ControlInterface
               type:     string,    value: cdc-wdm0
Parameter    7 name: Device.Cellular.X_RDK_ControlInterfaceStatus
               type:     string,    value: CLOSED
Parameter    8 name: Device.Cellular.X_RDK_DataInterface
               type:     string,    value: wwan0
Parameter    9 name: Device.Cellular.X_RDK_DataInterfaceLink
               type:     string,    value: IP_RAW
Parameter   10 name: Device.Cellular.CellularConfig
               type:     string,    value: None
Parameter   11 name: Device.Cellular.X_RDK_DeviceManagement.Imei
               type:     string,    value: 86837105057XXXX
Parameter   12 name: Device.Cellular.X_RDK_DeviceManagement.FactoryReset
               type:       bool,    value: false
Parameter   13 name: Device.Cellular.X_RDK_Firmware.CurrentImageVersion
               type:     string,    value: RM520NGLAAR03A03M4G
Parameter   14 name: Device.Cellular.X_RDK_Firmware.FallbackImageVersion
               type:     string,    value:
Parameter   15 name: Device.Cellular.InterfaceNumberOfEntries
               type:      ulong,    value: 1
Parameter   16 name: Device.Cellular.Interface.1.Enable
               type:       bool,    value: true
Parameter   17 name: Device.Cellular.Interface.1.Status
               type:     string,    value: Up
Parameter   18 name: Device.Cellular.Interface.1.Alias
               type:     string,    value:
Parameter   19 name: Device.Cellular.Interface.1.Name
               type:     string,    value:
Parameter   20 name: Device.Cellular.Interface.1.LastChange
               type:       uint,    value: 0
Parameter   21 name: Device.Cellular.Interface.1.LowerLayers
               type:     string,    value:
Parameter   22 name: Device.Cellular.Interface.1.X_RDK_RegisteredService
               type:     string,    value: PS-CS
Parameter   23 name: Device.Cellular.Interface.1.X_RDK_PhyConnectedStatus
               type:       bool,    value: true
Parameter   24 name: Device.Cellular.Interface.1.X_RDK_LinkAvailableStatus
               type:       bool,    value: true
Parameter   25 name: Device.Cellular.Interface.1.RegistrationRetries
               type:       uint,    value: 0
Parameter   26 name: Device.Cellular.Interface.1.MaxRegistrationRetries
               type:       uint,    value: 0
Parameter   27 name: Device.Cellular.Interface.1.RegistrationRetryTimer
               type:       uint,    value: 0
Parameter   28 name: Device.Cellular.Interface.1.IMEI
               type:     string,    value: 86837105057XXXX
Parameter   29 name: Device.Cellular.Interface.1.SupportedAccessTechnologies
               type:     string,    value: UMTS,LTE,NR
Parameter   30 name: Device.Cellular.Interface.1.PreferredAccessTechnologies
               type:     string,    value: ,NR
Parameter   31 name: Device.Cellular.Interface.1.CurrentAccessTechnology
               type:     string,    value: NR
Parameter   32 name: Device.Cellular.Interface.1.X_RDK_CellId
               type:     string,    value: 0
Parameter   33 name: Device.Cellular.Interface.1.X_RDK_RAT
               type:     string,    value: None
Parameter   34 name: Device.Cellular.Interface.1.X_RDK_RFCN
               type:       uint,    value: 0
Parameter   35 name: Device.Cellular.Interface.1.X_RDK_PlmnId
               type:     string,    value: 0
Parameter   36 name: Device.Cellular.Interface.1.X_RDK_AreaCode
               type:     string,    value: 0
Parameter   37 name: Device.Cellular.Interface.1.RSSI
               type:        int,    value: 0
Parameter   38 name: Device.Cellular.Interface.1.X_RDK_SNR
               type:        int,    value: 0
Parameter   39 name: Device.Cellular.Interface.1.RSRP
               type:        int,    value: 0
Parameter   40 name: Device.Cellular.Interface.1.RSRQ
               type:        int,    value: 0
Parameter   41 name: Device.Cellular.Interface.1.X_RDK_TRX
               type:        int,    value: 0
Parameter   42 name: Device.Cellular.Interface.1.X_RDK_RadioEnvConditions
               type:     string,    value: UNAVAILABLE
Parameter   43 name: Device.Cellular.Interface.1.X_RDK_Identification.Imei
               type:     string,    value: 86837105057XXXX
Parameter   44 name: Device.Cellular.Interface.1.X_RDK_Identification.Iccid
               type:     string,    value: 898821100000107XXXX
Parameter   45 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.RoamingEnable
               type:       bool,    value: false
Parameter   46 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.RoamingStatus
               type:     string,    value: HOME
Parameter   47 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.AvailableNetworksNumberOfEntries
               type:      ulong,    value: 1
Parameter   48 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.AvailableNetworks.1.Mcc
               type:     string,    value:
Parameter   49 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.AvailableNetworks.1.Mnc
               type:     string,    value:
Parameter   50 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.AvailableNetworks.1.Name
               type:     string,    value:
Parameter   51 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.AvailableNetworks.1.Allowed
               type:       bool,    value: false
Parameter   52 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.HomeNetwork.Mcc
               type:     string,    value: 0
Parameter   53 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.HomeNetwork.Mnc
               type:     string,    value: 0
Parameter   54 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.HomeNetwork.Name
               type:     string,    value: 999 70
Parameter   55 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.NetworkInUse.Mcc
               type:     string,    value: 0
Parameter   56 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.NetworkInUse.Mnc
               type:     string,    value: 0
Parameter   57 name: Device.Cellular.Interface.1.X_RDK_PlmnAccess.NetworkInUse.Name
               type:     string,    value: 999 70
Parameter   58 name: Device.Cellular.Interface.1.X_RDK_NeighborCellNumberOfEntries
               type:      ulong,    value: 0
Parameter   59 name: Device.Cellular.Interface.1.X_RDK_ContextProfileNumberOfEntries
               type:      ulong,    value: 1
Parameter   60 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Status
               type:     string,    value: ACTIVE
Parameter   61 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Type
               type:     string,    value: DEFAULT
Parameter   62 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Apn
               type:     string,    value: internet
Parameter   63 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.IpAddressFamily
               type:     string,    value: IPv4IPv6
Parameter   64 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv4Adress
               type:     string,    value: 192.168.100.11
Parameter   65 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv4SubnetMask
               type:     string,    value: 255.255.255.248
Parameter   66 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv4Gateway
               type:     string,    value: 192.168.100.12
Parameter   67 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv4PrimaryDns
               type:     string,    value: 8.8.8.8
Parameter   68 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv4SecondaryDns
               type:     string,    value: 8.8.4.4
Parameter   69 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv6Address
               type:     string,    value:
Parameter   70 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv6Gateway
               type:     string,    value:
Parameter   71 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv6PrimaryDns
               type:     string,    value:
Parameter   72 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.Ipv6SecondaryDns
               type:     string,    value:
Parameter   73 name: Device.Cellular.Interface.1.X_RDK_ContextProfile.1.MtuSize
               type:       uint,    value: 0
Parameter   74 name: Device.Cellular.Interface.1.X_RDK_Statistics.BytesSent
               type:       uint,    value: 5840
Parameter   75 name: Device.Cellular.Interface.1.X_RDK_Statistics.BytesReceived
               type:       uint,    value: 12769
Parameter   76 name: Device.Cellular.Interface.1.X_RDK_Statistics.PacketsSent
               type:       uint,    value: 0
Parameter   77 name: Device.Cellular.Interface.1.X_RDK_Statistics.PacketsReceived
               type:       uint,    value: 0
Parameter   78 name: Device.Cellular.Interface.1.X_RDK_Statistics.PacketsSentDrop
               type:       uint,    value: 0
Parameter   79 name: Device.Cellular.Interface.1.X_RDK_Statistics.PacketsReceivedDrop
               type:       uint,    value: 0
Parameter   80 name: Device.Cellular.Interface.1.X_RDK_Statistics.UpStreamMaxBitRate
               type:       uint,    value: 0
Parameter   81 name: Device.Cellular.Interface.1.X_RDK_Statistics.DownStreamMaxBitRate
               type:       uint,    value: 0
Parameter   82 name: Device.Cellular.X_RDK_UiccNumberOfEntries
               type:      ulong,    value: 1
Parameter   83 name: Device.Cellular.X_RDK_Uicc.1.Enable
               type:       bool,    value: true
Parameter   84 name: Device.Cellular.X_RDK_Uicc.1.Status
               type:     string,    value: VALID
Parameter   85 name: Device.Cellular.X_RDK_Uicc.1.FormFactor
               type:     string,    value: None
Parameter   86 name: Device.Cellular.X_RDK_Uicc.1.Application
               type:     string,    value: None
Parameter   87 name: Device.Cellular.X_RDK_Uicc.1.MnoName
               type:     string,    value:
Parameter   88 name: Device.Cellular.X_RDK_Uicc.1.Iccid
               type:     string,    value: 898821100000107XXXX
Parameter   89 name: Device.Cellular.X_RDK_Uicc.1.Msisdn
               type:     string,    value:
Parameter   90 name: Device.Cellular.X_RDK_Euicc.PowerEnable
               type:       bool,    value: false
Parameter   91 name: Device.Cellular.X_RDK_Euicc.Status
               type:     string,    value: EMPTY
Parameter   92 name: Device.Cellular.X_RDK_Euicc.FormFactor
               type:     string,    value: None
Parameter   93 name: Device.Cellular.X_RDK_Euicc.Application
               type:     string,    value: None
Parameter   94 name: Device.Cellular.X_RDK_Euicc.Imei
               type:     string,    value:
Parameter   95 name: Device.Cellular.X_RDK_Euicc.EIccid
               type:     string,    value:
Parameter   96 name: Device.Cellular.X_RDK_Euicc.MnoProfileNumberOfEntries
               type:      ulong,    value: 0
Parameter   97 name: Device.Cellular.AccessPointNumberOfEntries
               type:      ulong,    value: 1
Parameter   98 name: Device.Cellular.AccessPoint.0.Enable
               type:       bool,    value: true
Parameter   99 name: Device.Cellular.AccessPoint.0.X_RDK_Roaming
               type:       bool,    value: false
Parameter  100 name: Device.Cellular.AccessPoint.0.X_RDK_DefaultProfile
               type:       bool,    value: true
Parameter  101 name: Device.Cellular.AccessPoint.0.X_RDK_ProfileId
               type:       uint,    value: 0
Parameter  102 name: Device.Cellular.AccessPoint.0.Alias
               type:     string,    value:
Parameter  103 name: Device.Cellular.AccessPoint.0.Apn
               type:     string,    value: internet
Parameter  104 name: Device.Cellular.AccessPoint.0.X_RDK_ApnAuthentication
               type:     string,    value: NONE
Parameter  105 name: Device.Cellular.AccessPoint.0.Username
               type:     string,    value:
Parameter  106 name: Device.Cellular.AccessPoint.0.Password
               type:     string,    value:
Parameter  107 name: Device.Cellular.AccessPoint.0.X_RDK_IpAddressFamily
               type:     string,    value: IPv4IPv6
Parameter  108 name: Device.Cellular.AccessPoint.0.X_RDK_PdpInterfaceConfig
               type:     string,    value: NAS
```

A printout of the WAN Manager state while the cellular modem is active is below:

```
CR component name is: eRT.com.cisco.spvtg.ccsp.CR
subsystem_prefix eRT.
Execution succeed.
Parameter    1 name: Device.X_RDK_WanManager.CurrentActiveInterface
               type:     string,    value: wwan0
Parameter    2 name: Device.X_RDK_WanManager.CurrentStatus
               type:     string,    value: Up
Parameter    3 name: Device.X_RDK_WanManager.CurrentStandbyInterface
               type:     string,    value:
Parameter    4 name: Device.X_RDK_WanManager.InterfaceAvailableStatus
               type:     string,    value: LTE,1|SFP,0
Parameter    5 name: Device.X_RDK_WanManager.InterfaceActiveStatus
               type:     string,    value: LTE,1|SFP,0
Parameter    6 name: Device.X_RDK_WanManager.CurrentActiveDNS
               type:     string,    value: 8.8.8.8,8.8.4.4
Parameter    7 name: Device.X_RDK_WanManager.Interface.1.Selection.Enable
               type:       bool,    value: false
Parameter    8 name: Device.X_RDK_WanManager.Interface.1.Alias
               type:     string,    value:
Parameter    9 name: Device.X_RDK_WanManager.Interface.1.BaseInterfaceStatus
               type:     string,    value: Down
Parameter   10 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Address
               type:     string,    value:
Parameter   11 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Address
               type:     string,    value:
Parameter   12 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Prefix
               type:     string,    value:
Parameter   13 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Status
               type:     string,    value: Disabled
Parameter   14 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.VlanStatus
               type:     string,    value: Down
Parameter   15 name: Device.X_RDK_WanManager.Interface.2.Selection.Enable
               type:       bool,    value: true
Parameter   16 name: Device.X_RDK_WanManager.Interface.2.Alias
               type:     string,    value:
Parameter   17 name: Device.X_RDK_WanManager.Interface.2.BaseInterfaceStatus
               type:     string,    value: Up
Parameter   18 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv4Address
               type:     string,    value: 192.168.100.11
Parameter   19 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv6Address
               type:     string,    value:
Parameter   20 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv6Prefix
               type:     string,    value:
Parameter   21 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Status
               type:     string,    value: Up
Parameter   22 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.VlanStatus
               type:     string,    value: Up
Parameter   23 name: Device.X_RDK_WanManager.Interface.3.Selection.Enable
               type:       bool,    value: true
Parameter   24 name: Device.X_RDK_WanManager.Interface.3.Alias
               type:     string,    value:
Parameter   25 name: Device.X_RDK_WanManager.Interface.3.BaseInterfaceStatus
               type:     string,    value: Down
Parameter   26 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv4Address
               type:     string,    value:
Parameter   27 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv6Address
               type:     string,    value:
Parameter   28 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv6Prefix
               type:     string,    value:
Parameter   29 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Status
               type:     string,    value: Disabled
Parameter   30 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.VlanStatus
               type:     string,    value: Down
Parameter   31 name: Device.X_RDK_WanManager.CPEInterface.1.Phy.Status
               type:     string,    value: Down
Parameter   32 name: Device.X_RDK_WanManager.CPEInterface.1.Wan.Status
               type:     string,    value: Disabled
Parameter   33 name: Device.X_RDK_WanManager.CPEInterface.1.Wan.LinkStatus
               type:     string,    value: Down
Parameter   34 name: Device.X_RDK_WanManager.CPEInterface.2.Phy.Status
               type:     string,    value: Up
Parameter   35 name: Device.X_RDK_WanManager.CPEInterface.2.Wan.Status
               type:     string,    value: Up
Parameter   36 name: Device.X_RDK_WanManager.CPEInterface.2.Wan.LinkStatus
               type:     string,    value: Up
Parameter   37 name: Device.X_RDK_WanManager.CPEInterface.3.Phy.Status
               type:     string,    value: Down
Parameter   38 name: Device.X_RDK_WanManager.CPEInterface.3.Wan.Status
               type:     string,    value: Disabled
Parameter   39 name: Device.X_RDK_WanManager.CPEInterface.3.Wan.LinkStatus
               type:     string,    value: Down
Parameter   40 name: Device.X_RDK_WanManager.Version
               type:     string,    value: 1.5
Parameter   41 name: Device.X_RDK_WanManager.Enable
               type:       bool,    value: true
Parameter   42 name: Device.X_RDK_WanManager.Data
               type:     string,    value:
Parameter   43 name: Device.X_RDK_WanManager.AllowRemoteInterfaces
               type:       bool,    value: false
Parameter   44 name: Device.X_RDK_WanManager.ResetDefaultConfig
               type:       bool,    value: false
Parameter   45 name: Device.X_RDK_WanManager.RestorationDelay
               type:       uint,    value: 45
Parameter   46 name: Device.X_RDK_WanManager.WanFailoverData
               type:     string,    value:
Parameter   47 name: Device.X_RDK_WanManager.GroupNumberOfEntries
               type:       uint,    value: 2
Parameter   48 name: Device.X_RDK_WanManager.CPEInterfaceNumberOfEntries
               type:       uint,    value: 3
Parameter   49 name: Device.X_RDK_WanManager.InterfaceNumberOfEntries
               type:       uint,    value: 3
Parameter   50 name: Device.X_RDK_WanManager.DnsConnectivityCheck.Enable
               type:       bool,    value: false
Parameter   51 name: Device.X_RDK_WanManager.Group.1.Policy
               type:     string,    value: AUTOWAN_MODE
Parameter   52 name: Device.X_RDK_WanManager.Group.1.ResetSelectedInterface
               type:       bool,    value: false
Parameter   53 name: Device.X_RDK_WanManager.Group.2.Policy
               type:     string,    value: AUTOWAN_MODE
Parameter   54 name: Device.X_RDK_WanManager.Group.2.ResetSelectedInterface
               type:       bool,    value: false
Parameter   55 name: Device.X_RDK_WanManager.CPEInterface.1.AliasName
               type:     string,    value:
Parameter   56 name: Device.X_RDK_WanManager.CPEInterface.1.DisplayName
               type:     string,    value: WanOE
Parameter   57 name: Device.X_RDK_WanManager.CPEInterface.2.AliasName
               type:     string,    value:
Parameter   58 name: Device.X_RDK_WanManager.CPEInterface.2.DisplayName
               type:     string,    value: LTE
Parameter   59 name: Device.X_RDK_WanManager.CPEInterface.3.AliasName
               type:     string,    value:
Parameter   60 name: Device.X_RDK_WanManager.CPEInterface.3.DisplayName
               type:     string,    value: SFP
Parameter   61 name: Device.X_RDK_WanManager.Interface.1.EnableOperStatusMonitor
               type:       bool,    value: false
Parameter   62 name: Device.X_RDK_WanManager.Interface.1.ConfigureWanEnable
               type:       bool,    value: false
Parameter   63 name: Device.X_RDK_WanManager.Interface.1.EnableCustomConfig
               type:       bool,    value: false
Parameter   64 name: Device.X_RDK_WanManager.Interface.1.CustomConfigPath
               type:     string,    value:
Parameter   65 name: Device.X_RDK_WanManager.Interface.1.Name
               type:     string,    value: eth6
Parameter   66 name: Device.X_RDK_WanManager.Interface.1.DisplayName
               type:     string,    value: WanOE
Parameter   67 name: Device.X_RDK_WanManager.Interface.1.BaseInterface
               type:     string,    value: Device.Ethernet.X_RDK_Interface.2
Parameter   68 name: Device.X_RDK_WanManager.Interface.1.Status
               type:     string,    value: Not Used
Parameter   69 name: Device.X_RDK_WanManager.Interface.1.Reset
               type:       bool,    value: false
Parameter   70 name: Device.X_RDK_WanManager.Interface.1.OperationalStatus
               type:     string,    value: Unknown
Parameter   71 name: Device.X_RDK_WanManager.Interface.1.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter   72 name: Device.X_RDK_WanManager.Interface.1.VirtualInterfaceNumberOfEntries
               type:       uint,    value: 1
Parameter   73 name: Device.X_RDK_WanManager.Interface.1.Selection.Timeout
               type:       uint,    value: 60
Parameter   74 name: Device.X_RDK_WanManager.Interface.1.Selection.Priority
               type:        int,    value: 1
Parameter   75 name: Device.X_RDK_WanManager.Interface.1.Selection.Status
               type:     string,    value: Not Selected
Parameter   76 name: Device.X_RDK_WanManager.Interface.1.Selection.RequiresReboot
               type:       bool,    value: false
Parameter   77 name: Device.X_RDK_WanManager.Interface.1.Selection.Group
               type:       uint,    value: 1
Parameter   78 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Enable
               type:       bool,    value: true
Parameter   79 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Name
               type:     string,    value: eth6
Parameter   80 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Alias
               type:     string,    value: WANOE
Parameter   81 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableMAPT
               type:       bool,    value: false
Parameter   82 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableDSLite
               type:       bool,    value: false
Parameter   83 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableIPoEHealthCheck
               type:       bool,    value: false
Parameter   84 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Timeout
               type:       uint,    value: 20
Parameter   85 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.Reset
               type:       bool,    value: false
Parameter   86 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter   87 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.VLANNumberOfEntries
               type:       uint,    value: 0
Parameter   88 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.Mode
               type:     string,    value: Dual Stack
Parameter   89 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.PreferredMode
               type:     string,    value: DualStack
Parameter   90 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Source
               type:     string,    value: DHCP
Parameter   91 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Source
               type:     string,    value: DHCP
Parameter   92 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Status
               type:     string,    value: Down
Parameter   93 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Status
               type:     string,    value: Down
Parameter   94 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.Interface
               type:     string,    value: Device.IP.Interface.1
Parameter   95 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.DHCPv4Interface
               type:     string,    value: Device.DHCPv4.Client.1
Parameter   96 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.DHCPv6Interface
               type:     string,    value: Device.DHCPv6.Client.1
Parameter   97 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.PPP.Interface
               type:     string,    value:
Parameter   98 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.PPP.IPCPStatus
               type:     string,    value: Down
Parameter   99 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.PPP.IPv6CPStatus
               type:     string,    value: Down
Parameter  100 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.PPP.Status
               type:     string,    value: Down
Parameter  101 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
               type:     string,    value: Down
Parameter  102 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.Path
               type:     string,    value:
Parameter  103 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.DSLite.Status
               type:     string,    value: Down
Parameter  104 name: Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.DSLite.Path
               type:     string,    value:
Parameter  105 name: Device.X_RDK_WanManager.Interface.2.EnableOperStatusMonitor
               type:       bool,    value: false
Parameter  106 name: Device.X_RDK_WanManager.Interface.2.ConfigureWanEnable
               type:       bool,    value: false
Parameter  107 name: Device.X_RDK_WanManager.Interface.2.EnableCustomConfig
               type:       bool,    value: false
Parameter  108 name: Device.X_RDK_WanManager.Interface.2.CustomConfigPath
               type:     string,    value:
Parameter  109 name: Device.X_RDK_WanManager.Interface.2.Name
               type:     string,    value: wwan0
Parameter  110 name: Device.X_RDK_WanManager.Interface.2.DisplayName
               type:     string,    value: LTE
Parameter  111 name: Device.X_RDK_WanManager.Interface.2.BaseInterface
               type:     string,    value: Device.Cellular.Interface.1
Parameter  112 name: Device.X_RDK_WanManager.Interface.2.Status
               type:     string,    value: Active
Parameter  113 name: Device.X_RDK_WanManager.Interface.2.Reset
               type:       bool,    value: false
Parameter  114 name: Device.X_RDK_WanManager.Interface.2.OperationalStatus
               type:     string,    value: Unknown
Parameter  115 name: Device.X_RDK_WanManager.Interface.2.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter  116 name: Device.X_RDK_WanManager.Interface.2.VirtualInterfaceNumberOfEntries
               type:       uint,    value: 1
Parameter  117 name: Device.X_RDK_WanManager.Interface.2.Selection.Timeout
               type:       uint,    value: 20
Parameter  118 name: Device.X_RDK_WanManager.Interface.2.Selection.Priority
               type:        int,    value: 1
Parameter  119 name: Device.X_RDK_WanManager.Interface.2.Selection.Status
               type:     string,    value: Selected
Parameter  120 name: Device.X_RDK_WanManager.Interface.2.Selection.RequiresReboot
               type:       bool,    value: false
Parameter  121 name: Device.X_RDK_WanManager.Interface.2.Selection.Group
               type:       uint,    value: 1
Parameter  122 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Enable
               type:       bool,    value: true
Parameter  123 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Name
               type:     string,    value: wwan0
Parameter  124 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Alias
               type:     string,    value: LTE
Parameter  125 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.EnableMAPT
               type:       bool,    value: false
Parameter  126 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.EnableDSLite
               type:       bool,    value: false
Parameter  127 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.EnableIPoEHealthCheck
               type:       bool,    value: false
Parameter  128 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Timeout
               type:       uint,    value: 0
Parameter  129 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.Reset
               type:       bool,    value: false
Parameter  130 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter  131 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.VLANNumberOfEntries
               type:       uint,    value: 0
Parameter  132 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.Mode
               type:     string,    value: Dual Stack
Parameter  133 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.PreferredMode
               type:     string,    value: DualStack
Parameter  134 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv4Source
               type:     string,    value: Static
Parameter  135 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv6Source
               type:     string,    value: Static
Parameter  136 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv4Status
               type:     string,    value: Up
Parameter  137 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.IPv6Status
               type:     string,    value: Down
Parameter  138 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.Interface
               type:     string,    value:
Parameter  139 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.DHCPv4Interface
               type:     string,    value: Device.DHCPv4.Client.1
Parameter  140 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.IP.DHCPv6Interface
               type:     string,    value: Device.DHCPv6.Client.1
Parameter  141 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.PPP.Interface
               type:     string,    value:
Parameter  142 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.PPP.IPCPStatus
               type:     string,    value: Down
Parameter  143 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.PPP.IPv6CPStatus
               type:     string,    value: Down
Parameter  144 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.PPP.Status
               type:     string,    value: Down
Parameter  145 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.MAP.MAPTStatus
               type:     string,    value: Down
Parameter  146 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.MAP.Path
               type:     string,    value:
Parameter  147 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.DSLite.Status
               type:     string,    value: Down
Parameter  148 name: Device.X_RDK_WanManager.Interface.2.VirtualInterface.1.DSLite.Path
               type:     string,    value:
Parameter  149 name: Device.X_RDK_WanManager.Interface.3.EnableOperStatusMonitor
               type:       bool,    value: false
Parameter  150 name: Device.X_RDK_WanManager.Interface.3.ConfigureWanEnable
               type:       bool,    value: false
Parameter  151 name: Device.X_RDK_WanManager.Interface.3.EnableCustomConfig
               type:       bool,    value: false
Parameter  152 name: Device.X_RDK_WanManager.Interface.3.CustomConfigPath
               type:     string,    value:
Parameter  153 name: Device.X_RDK_WanManager.Interface.3.Name
               type:     string,    value: eth8
Parameter  154 name: Device.X_RDK_WanManager.Interface.3.DisplayName
               type:     string,    value: SFP
Parameter  155 name: Device.X_RDK_WanManager.Interface.3.BaseInterface
               type:     string,    value: Device.Ethernet.X_RDK_Interface.3
Parameter  156 name: Device.X_RDK_WanManager.Interface.3.Status
               type:     string,    value: Not Used
Parameter  157 name: Device.X_RDK_WanManager.Interface.3.Reset
               type:       bool,    value: false
Parameter  158 name: Device.X_RDK_WanManager.Interface.3.OperationalStatus
               type:     string,    value: Unknown
Parameter  159 name: Device.X_RDK_WanManager.Interface.3.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter  160 name: Device.X_RDK_WanManager.Interface.3.VirtualInterfaceNumberOfEntries
               type:       uint,    value: 1
Parameter  161 name: Device.X_RDK_WanManager.Interface.3.Selection.Timeout
               type:       uint,    value: 20
Parameter  162 name: Device.X_RDK_WanManager.Interface.3.Selection.Priority
               type:        int,    value: 2
Parameter  163 name: Device.X_RDK_WanManager.Interface.3.Selection.Status
               type:     string,    value: Not Selected
Parameter  164 name: Device.X_RDK_WanManager.Interface.3.Selection.RequiresReboot
               type:       bool,    value: false
Parameter  165 name: Device.X_RDK_WanManager.Interface.3.Selection.Group
               type:       uint,    value: 1
Parameter  166 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Enable
               type:       bool,    value: true
Parameter  167 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Name
               type:     string,    value: eth8
Parameter  168 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Alias
               type:     string,    value: SFPOE
Parameter  169 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.EnableMAPT
               type:       bool,    value: false
Parameter  170 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.EnableDSLite
               type:       bool,    value: false
Parameter  171 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.EnableIPoEHealthCheck
               type:       bool,    value: false
Parameter  172 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Timeout
               type:       uint,    value: 20
Parameter  173 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.Reset
               type:       bool,    value: false
Parameter  174 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.MarkingNumberOfEntries
               type:       uint,    value: 0
Parameter  175 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.VLANNumberOfEntries
               type:       uint,    value: 0
Parameter  176 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.Mode
               type:     string,    value: Dual Stack
Parameter  177 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.PreferredMode
               type:     string,    value: DualStack
Parameter  178 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv4Source
               type:     string,    value: DHCP
Parameter  179 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv6Source
               type:     string,    value: DHCP
Parameter  180 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv4Status
               type:     string,    value: Down
Parameter  181 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.IPv6Status
               type:     string,    value: Down
Parameter  182 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.Interface
               type:     string,    value:
Parameter  183 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.DHCPv4Interface
               type:     string,    value: Device.DHCPv4.Client.3
Parameter  184 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.IP.DHCPv6Interface
               type:     string,    value: Device.DHCPv6.Client.3
Parameter  185 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.PPP.Interface
               type:     string,    value:
Parameter  186 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.PPP.IPCPStatus
               type:     string,    value: Down
Parameter  187 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.PPP.IPv6CPStatus
               type:     string,    value: Down
Parameter  188 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.PPP.Status
               type:     string,    value: Down
Parameter  189 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.MAP.MAPTStatus
               type:     string,    value: Down
Parameter  190 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.MAP.Path
               type:     string,    value:
Parameter  191 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.DSLite.Status
               type:     string,    value: Down
Parameter  192 name: Device.X_RDK_WanManager.Interface.3.VirtualInterface.1.DSLite.Path
               type:     string,    value:
```


## RNDIS

(TODO)

Original PR: https://github.com/rdkcentral/meta-rdk-bsp-arm/pull/80