# Roadmap
## Motivation for 2.0
In 2015, the authors of homebridge and hap-nodejs introduced a new pattern for platforms and accessories. That new technique is almost incompatible to the old one - which, for compatibility reasons, works until today.  
New features were
 - caching of accessories: The accessories are all there upon homebridge start as you left them when shutting down - at least from HomeKit perspective, because the plugins still have to re-establish the functionality. Advantage: HomeKit sometimes purges missing accessories from scenes etc. This is absolutely reproducible if an accessories shows up with missing services! With the caching mechanism the accessories show up at startup with the same HomeKit signature. Plugins can change that (e.g. add a service) at runtime, which is also new.  
 - The current way of configuring homebridge in a configuration text file lead to hundreds of questions in different forums around the planet. I wanted to have a nice web GUI that can run on a Raspberry PI that also can host homebridge.  
 - Mappings between KNX and HomeKit are required for a lot of properties/characteristics, beginning with basics like Room Temperature Controllers which simply use different standards, and Shutters (which, as an example, are *100% closed* in KNX and *100% open* in HomeKit; of course, only the % value is transmitted...)

## Planned improvements
### Web GUI
The configuration should be done with mouse clicks for the most part.  

### Group Address configuration
Group addresses should have attributes that are constant for the whole application:
- Readable
- Writable
- Read at startup
- Data Point Type (DPT)
- Description  
Most of it could be imported from ETS exports.

### Built in mapping engine
- Mappings should be extensible
- Mapping modules should be separated files for better updating/adding
