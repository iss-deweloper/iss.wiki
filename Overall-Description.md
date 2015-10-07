# ISS
ISS is a place where an author may add a visual content and publish it on the defined set of screens.

ISS allows to add content easily from:
* local graphic files
* remote graphic files
* remote pages (using iframes)

Content may have it's validity period set. That allows to pre-define content to be show in future and also to limit its validity period to certain date.

![](https://docs.google.com/drawings/d/1-YN7IuyEiLghJM91TwdpWryJaiPSNIuoVL3vDeCmevY/pub?w=960&h=720)
Content is distributed over screens depending on tags attached to the content and to the screen.

## Technical description

ISS is a J2EE application that uses JPA to communicate with SQL Database where all configuration is stored.
ISS works successfully on Tomcat7 AS as well as on JBoss AS. MySQL is an example of database that can be used. 
![](https://docs.google.com/drawings/d/1I_Vxqjp4j5kSCjfpPLUvi5UZKFDnDtDPUiH75MY3aRA/pub?w=866&h=368)

## Internal Architecture
### Views (pages) 
![ssoA6ObH5FXnArKMMpPr6iw.png](https://draftin.com:443/images/15295?token=Ff0ATE9x_g05GQ9Iexk87wfwzMdX8AAruIm-gSCR2TwtHsRfHXyRalon64GcXkPFbdem63305KM3KCaoVmTsdRE)

[[View Detailed Description]]

### Database
![ISS DB](https://draftin.com:443/images/15296?token=dZ_hnFRyVjYA5kKwePnXX1anQgNKUWhFk9SIWChmj-4iCN2OutSNlBq13SCIyFhkEcfBZqYclhIkVCzppWdGJ8o)

[[Database Details]]
