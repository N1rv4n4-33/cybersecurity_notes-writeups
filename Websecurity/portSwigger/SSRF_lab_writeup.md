##  Basic SSRF against the local server

This lab has a stock check feature which fetches data from an internal system.

To solve the lab, change the stock check URL to access the admin interface at `http://localhost/admin` and delete the user `carlos`.

1. Browse to `/admin` and observe that you can't directly access the admin page.


![[Pasted image 20261117103539.png]]


  2.Visit a product, click "Check stock", intercept the request in Burp Suite, and send it to Burp Repeater.

![[Pasted image 20261117104322.png]]


Change the URL in the `stockApi` parameter to `http://localhost/admin`. This should display the administration interface.

![[Pasted image 20261117104527.png]]


Read the HTML to identify the URL to delete the target user, which is:

http://localhost/admin/delete?username=carlos


![[Pasted image 20261117104730.png]]


Submit this URL in the `stockApi` parameter, to deliver the SSRF attack.

![[Pasted image 20261117105038.png]]


then viewing the response in the browser we see :

![[Pasted image 20261117105146.png]]


## Basic SSRF against another back-end system


This lab has a stock check feature which fetches data from an internal system.

To solve the lab, use the stock check functionality to scan the internal `192.168.0.X` range for an admin interface on port `8080`, then use it to delete the user `carlos`.

1. Visit a product, click **Check stock**, intercept the request in Burp Suite, and send it to Burp Intruder.


![[Pasted image 20261117110027.png]]


2. Change the `stockApi` parameter to `http://192.168.0.1:8080/admin` then highlight the final octet of the IP address (the number `1`) and click **Add §**.

![[Pasted image 20261117110643.png]]


3. Click **Start attack**.

4. Click on the **Status** column to sort it by status code ascending. You should see a single entry with a status of `200`, showing an admin interface.

![[Pasted image 20261117111432.png]]


5. Click on this request, send it to Burp Repeater, and change the path in the `stockApi` to: `/admin/delete?username=carlos`


![[Pasted image 20261117111641.png]]


![[Pasted image 20261117112002.png]]


## Lab: SSRF with blacklist-based input filter

This lab has a stock check feature which fetches data from an internal system.
To solve the lab, change the stock check URL to access the admin interface at `http://localhost/admin` and delete the user `carlos`.
The developer has deployed two weak anti-SSRF defenses that you will need to bypass.



1. Visit a product, click "Check stock", intercept the request in Burp Suite, and send it to Burp Repeater.
2. Change the URL in the `stockApi` parameter to `http://127.0.0.1/` and observe that the request is blocked.

![[Pasted image 20261117112906.png]]

 Bypass the block by changing the URL to: `http://127.1/`
![[Pasted image 20261117113114.png]]


 Change the URL to `http://127.1/admin` and observe that the URL is blocked again.

![[Pasted image 20261117113226.png]]

Obfuscate the "a" by double-URL encoding it to %2561 to access the admin interface and delete the target user.

![[Pasted image 20261117131330.png]]


![[Pasted image 20261117131518.png]]


## Lab: SSRF with filter bypass via open redirection vulnerability

This lab has a stock check feature which fetches data from an internal system.

To solve the lab, change the stock check URL to access the admin interface at `http://192.168.0.12:8080/admin` and delete the user `carlos`.

The stock checker has been restricted to only access the local application, so you will need to find an open redirect affecting the application first.

1. Visit a product, click "Check stock", intercept the request in Burp Suite, and send it to Burp Repeater.
2. Try tampering with the `stockApi` parameter and observe that it isn't possible to make the server issue the request directly to a different host.

![[Pasted image 20261117133216.png]]

3. Click "next product" and observe that the `path` parameter is placed into the Location header of a redirection response, resulting in an open redirection.

![[Pasted image 20261117133424.png]]

4. Create a URL that exploits the open redirection vulnerability, and redirects to the admin interface, and feed this into the `stockApi` parameter on the stock checker:
    
    `/product/nextProduct?path=http://192.168.0.12:8080/admin`


![[Pasted image 20261117141608.png]]

5. Observe that the stock checker follows the redirection and shows you the admin page.

![[Pasted image 20261117141232.png]]


6. Amend the path to delete the target user:
    
    `/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos`
   
     use  double url encoding :
     
```
stockApi=%2Fproduct%2FnextProduct%3Fpath%3Dhttp%253A%252F%252F192.168.0.12%253A8080%252Fadmin%252Fdelete%253Fusername%253Dcarlos
```


![[Pasted image 20261117151010.png]]


    
    `/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos`


![[Pasted image 20261117150936.png]]


## Lab: Blind SSRF with out-of-band detection

This site uses analytics software which fetches the URL specified in the Referer header when a product page is loaded.

To solve the lab, use this functionality to cause an HTTP request to the public Burp Collaborator server.

#### Note

To prevent the Academy platform being used to attack third parties, our firewall blocks interactions between the labs and arbitrary external systems. To solve the lab, you must use Burp Collaborator's default public server.

1. Visit a product, intercept the request in Burp Suite, and send it to Burp Repeater.
2. Go to the Repeater tab. Select the Referer header, right-click and select "Insert Collaborator Payload" to replace the original domain with a Burp Collaborator generated domain. Send the request


![[Pasted image 20261117153839.png]]

3. Go to the Collaborator tab, and click "Poll now". If you don't see any interactions listed, wait a few seconds and try again, since the server-side command is executed asynchronously.

4. You should see some DNS and HTTP interactions that were initiated by the application as the result of your payload.







