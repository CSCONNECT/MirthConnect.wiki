Please find below  Mirth Connect  User Manual for overall usage.
http://info.mirth.com/rs/nextgen/images/MConn_v3_0_1_UserGuide.pdf [Mirth Connect]
https://www.adldata.org/download/Manuals/Mirth_Connect_3.4_Users_Guide.pdf [NextGen] 
 
Mirth Connect USER API v3.0.1 http://javadocs.mirthcorp.com/connect/3.0.1/user-api/
Latest Open Source Code available, you may clone and work on the same https://github.com/CSCONNECT/MirthConnect
 
Mirth Connect USER API v3.4.1  http://javadocs.mirthcorp.com/connect/3.4.1/user-api/
 
Tips for Java Devs,
 
* 	Java codes can be used in Mirth, you just need to use full package name in JavaScript, then it will work. I can share sample code.
* 	User libs can be written and shared among channels
* 	Custom Libs can be deployed as jar files into customlib directory and written java routines can be used
 
Tips for Integration Specialist,
* 	Supports Multiple Destinations and transformation can be done in source or in any destination
* 	One channel’s output can be another’s input
* 	Response map can be customized in any destination
* 	Filter can be set in source and/or any destination

Tips for Architect
* 	There is a client API, you can consume and conduct Mirth from your interface, (we do it in one project).
* 	Mirth can use it’s own Queuing mechanism
* 	Deployment levels define data storage limits, pruning options and the selection of Mirth connect DB are some options
* 	NEXTGEN sell custom plugins, but to expand Mirth Connect features we have above source code in CSCONNECT public repository
* 	User authorization in Mirth is commercial feature, but can be segmented if we use Client API, developing new extensions are also possible 
* 	SSL Manager is part of commercial but there are some reverse proxy and tunneling workaround I noticed people follow. Let’s check..
