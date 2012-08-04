You can store all your Camera Life photos on a remote server and access those photos via FTP.
The webclient accesses a photo The webserver accepts this request and accesses the photo from the PhotoStore The webserver delivers the photo to the webclient.
This paradigm works over SSH (SFTP), FTP, remote HTTP servers, or anything supported by php: http://php.net/manual/en/wrappers.php
Instructions: Log in as admin and go to your Administration site. Under PhotoStore, choose the Remote module and input URLs as PHP expects them.