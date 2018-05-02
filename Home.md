# **Final Report - Advanced Science Gateway Architectures Fall '17**  
  
![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png)
 
# Apache Airavata

##  NextCloud as Airavata File Storage
### What is Nextcloud?

Nextcloud provides a common file access layer through its Universal File Access, keeping data where it is and retaining the management and control mechanisms IT currently has in place to manage risk. Nextcloud brings data from cloud storage, Windows network drive and legacy data storage to users in a single, easy interface empowering them to access, sync and share files on any device, wherever they are, managed, secured and controlled by IT
![NextCloud Architecture](https://preview.ibb.co/caqBJn/next_arch.png)  
**NextCloud Architecture**   
The Nextcloud Server is a PHP web application running on a Linux web server like Apache or NGINX. It stores file sharing information, user details, application data and configuration as well as file information in a database (MySQL). The storage layer can leverage any storage protocol that can be mounted on a server, like NFS, GFS2, Windows Network Drive, CIFS, Red Hat Storage, IBM Elastic Storage and object stores compatible with SWIFT and S3. It is also possible to mount Windows home directories, (s)FTP, WebDAV and external cloud storage services like Google Drive and Dropbox in the user storage. 

### Using Nextcloud as File Storage with Airavata:
Nextcloud stores user files in standard file system formats, supporting most enterprise file storage systems. Storage can either be mounted on the server Nextcloud runs on or through the Nextcloud interface which also supports Swift and S3 object stores or compliant systems, FTP, NFS and others. Currently Airavata uses local file storage to store data files related to a user. The Airavata clients use the HTTP or the SFTP protocols in order to upload the files to the Airavata file storage. Using NextCloud for Airavata file storage could solve two problems related to future implementations of Airavata viz. Data Ingestion and API for file uploads. 

![Client API for upload](https://image.ibb.co/hqJyyn/client_API.png)

### Keycloak Configuration with Nextcloud:
Since Airavata uses Keycloak as an identity provider, the first step was to check whether Nextcloud could be integrated with Keycloak. Using SSO and SAML app for Nextcloud it is easy to integrate existing single sign on solution with Nextcloud. I have successfully configured Nextcloud with Keycloak as the identity provider. 

- Steps to configure Keycloak with Nextcloud using SAML:
	https://stackoverflow.com/a/48400813/3446129
	https://docs.nextcloud.com/server/11/admin_manual/configuration_server/sso_configuration.html - configuring-saml-2-0

- Nextcloud with Keycloak configured on a Jetstream instance: http://149.165.157.194/index.php

The Nextcloud v12 also supports OAuth2 authentication method and various other enterprise authentication methods    
**Ref**: https://nextcloud.com/blog/security-in-nextcloud-12-new-authentication-mechanisms/ 

### Importing large data into a Nextcloud server:
Nextcloud stores all the user data in its data directory (nextcloud/data/<username>/files). Given below is the data directory hierarchy of Nextcloud.

So, basically any files/folders can be imported to the <username>/files directory and then run a scan on all the user directories to map the imported files/folders in the database. 

In order to migrate large data, the data present in the external drive can be mounted or by configuring an FTP server where data is present or by directly copying the data into the Nextcloud data directory (verified). 

Given below are the general steps to follow while importing data to Nextcloud 
- Move/copy the files/folders to nextcloud data directory.
- Run the scan command using the next cloud occ utility   
**sudo nextcloud.occ files:scan –all**

**Ref:** https://help.nextcloud.com/t/tutorial-how-to-migrate-mass-data-to-a-new-nextcloud-server/9418

### Client API:
NextCloud provides WebDAV api for file related operations like listing directories, downloading and uploading files etc. There is no available Java API mentioned in the Nextcloud developer manual but there is one open source implementation of Java API available here https://github.com/a-schild/nextcloud-java-api. However, as of now this API does not contain the method to download a file. The missing method could be implemented by referring the Nextcloud Android library https://github.com/nextcloud/android-library. The goal is to develop Airavata API methods that expose file related operations by communicating with the NextCloud server. Another way to do this would be to use an open source WebDAV Java client like Sardine(https://github.com/lookfirst/sardine) and wrap it inside Airavata API methods.  

![Sardine](https://preview.ibb.co/d5ZDyn/airavata_nextcloud_Client_lib.png)

