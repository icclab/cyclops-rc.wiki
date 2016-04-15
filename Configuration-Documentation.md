### Configuration variables documentation

**Configuration variables**

Environment Variable                     *(Common in all use-cases)*
```env
Environment=Openstack                    #This will change depending on the use-case (Openstack, Cloudstack or Events are the currently available options. In new versions this is going to be unified)
```

Database Variables *(Common in all use-cases)*
```database
InfluxDBURL=http://localhost:8086        #IP where the InfluxDB is deployed
InfluxDBPassword=root                    #InfluxDB username
InfluxDBUsername=root                    #InfluxDB password
dbName=rc_service                        #Name of the RC database
eventsDbName=event                       #Name of the event database
cdrRecord=cdr                            #Name of the CDR record in the database
```

Cyclops Endpoints *(Common in all use-cases)*
```cyclops
UDRServiceUrl=http://localhost:8080/udr  #IP where the UDR service is deployed
RCServiceUrl=http://localhost:8080/rc    #IP where the RC service is deployed
```

Scheduler parameters                     *(Common in all use-cases)*
```scheduler
ScheduleFrequency=600                    #Frequency (in seconds) for the UDR generation
```