![[cache3.png]]![[cache1.png]]

opening the lab url we land on the login page :
![[cache2.png]]

after login in we can see that the response cantaines our api key 
![[cache3.png]]

## Identify a path mapping discrepancy

1. In **Proxy > HTTP history**, right-click the `GET /my-account` request and select **Send to Repeater**.
![[cache4.png]]
2. Go to the **Repeater** tab. Add an arbitrary segment to the base path, for example change the path to `/my-account/abc`.
3. Send the request. Notice that you still receive a response containing your API key. This indicates that the origin server abstracts the URL path to `/my-account`.

![[cache5.png]]

4. Add a static extension to the URL path, for example `/my-account/abc.js`.
    
5. Send the request. Notice that the response contains the `X-Cache: miss` and `Cache-Control: max-age=30` headers. The `X-Cache: miss` header indicates that this response wasn't served from the cache. The `Cache-Control: max-age=30` header suggests that if the response has been cached, it should be stored for 30 seconds.
![[cache6.png]]

6. Resend the request within 30 seconds. Notice that the value of the `X-Cache` header changes to `hit`. This shows that it was served from the cache. From this, we can infer that the cache interprets the URL path as `/my-account/abc.js` and has a cache rule based on the `.js` static extension. You can use this payload for an exploit.

## Craft an exploit

1. In Burp's browser, click **Go to exploit server**.
    
2. In the **Body** section, craft an exploit that navigates the victim user `carlos` to the malicious URL that you crafted earlier. Make sure to change the arbitrary path segment you added, so the victim doesn't receive your previously cached response:
    
    `<script>document.location="https://YOUR-LAB-ID.web-security-academy.net/my-account/wcd.js"</script>`

