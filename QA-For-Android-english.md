## Frequently Asked Questions (Q&A)

Q: What is `APP_ID` to set SDK?

A: Geniee issues the ID to manage AdZones.

---

Q: Please tell me meaning of the type of set to SDK `GNAdSize` argument.  

A: About the kind of argument, please see ask [setting of ad size type](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Banner-Integration-For-Android).

---

Q: 320x100 size AdZone has been published shifted to upper position.

A: Please set `GNAdSize.W320H100` to `GNAdSize`Parameter of SDK implementation source.  

---

Q: I have a trouble, ads does not display on Screen.

A: I ask you to confirm under following.  
- Have you set delivery for `APP_ID` to SDK? 
- Is it registered AdSource in `APP_ID` zone?  
- Is "Delivery status" of AdSource registered "Delivery Now"?  
- You set debug log output, and then do you check error in output logs? 

If you can not resolve even it on confirmation of the above,  
please contact our media sales representative. (media@geniee.co.jp)
