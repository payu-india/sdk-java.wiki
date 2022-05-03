PayU Java Serverside sdk

----------
Steps to integrate with sdk
-------------
e.g. open java-sdk in maven post downloading the sdk.
Follow below in the class you want to integrate with:

1). Import PayU package 
```
import com.payu.*;
 
```

2). Create an object for PayUClient : 

    PayuClient payuClient = PayuClient.init('<payu_key>', '<payu_salt>'); 

3). Pass params for generating hash to authenticate a transaction : 
 
    HasherParams hasherParams = new HashParams.Builder() 

    .setTxnId("<txnId>")  

    .setAmount("<amount>") 

    .setProductInfo("<productInfo>") 

    .setFirstName("<firstName>") 

    .setEmail("<email>") 

    .build(); 

    String hashStr = payuClient.hasher.generateHash(hashParams); 


4). Import package for http request
```
import okhttp3.*; 
 
```
5). Create hash for update udf API

    PayuAPIHash udfUpdateHash = new  PayuAPIHash(); 
    udfUpdateHash.key = payuClient.hasher.yourKey);  
    udfUpdateHash.var1 = "e5b8663df04581c085f9"; 
    udfUpdateHash.salt = payuClient.hasher.yourSalt(); 
    e.g. 
    String hashForUdfUpdateApi =  udfUpdateHash.generateHashForUdfUpdteApi(); 

6). Create UDF update API with params: 

    PayuUdfs udfUpdate = new PayuUdfs(); 
    udfUpdate.key = "yourKey"; 
    udfUpdate.var1 = "e5b8663df04581c085f9"; 
    udfUpdate.var2 = "8000123"; 
    udfUpdate.var3 = "4334343"; 
    udfUpdate.var4 = "434343"; 
    udfUpdate.var5 = "Abcd123"; 
    udfUpdate.var6 = "INV0000000dd0599100"; 

// Set environment as "Test" for testing the flow & environment="Production" before moving to live

    udfUpdate.environment = "Test"; 
    udfUpdate.hash = hashForUdfUpdateApi; 

7). Reverse hash calculation:  

    String reverseHash = "<payuHash>" // hash received after payment from payu 

    String txnStatus = "<payuTxnStatus>"// txn status received after payment from payu 

    boolean isVerified = payu.hash.validateHash(reverse_hash, txnStatus, hashParams); 

    Map<String, String> optionalParams = new HashMap<String, String>(); 

    HashParams hashParams = new HashParams.Builder() 

    .setTxnId("<txnId>") 

    .setAmount("<amount>") 

    .setProductInfo("<productInfo>") 

    .setProductInfo("<productInfo>") 

    .setFirstName("<firstName>") 

    .setEmail("<email>") 

    .setUdf1("<userDefinedParam1>") 

    .setUdf2("<userDefinedParam2>") 

    .setAdditionalCharges("<additionalCharges>") 

    .build(); 

    boolean isVerified = payuClient.hasher.validateHash(reverse_hash, txnStatus, hashParams);``` 

8). Calculate hash for uploading invoice :

    PayuAPIHash hashInvoice = new  PayuAPIHash(); 
    hashInvoice.key = payuClient.hasher.yourKey();
    hashInvoice.var1 = "403993715525825059"; 
    hashInvoice.salt = payuClient.hasher.yourSalt();
    hashForUdfUpdateApi =  hashInvoice.generateHashForInvoiceUploadApi();


9). Call to upload invoice through SDK:

    PayuUpdateInvoice invoiceUpload = new PayuUpdateInvoice(); 
    invoiceUpload.key = "DGy1hY"; 
    invoiceUpload.environment = "Test"; 
    invoiceUpload.var1 = "403993715525825059"; 
    invoiceUpload.var2 = "INV0000000001"; 
    invoiceUpload.var3 = "Invoice"; 

// attach your invoice with file path & fileName

    invoiceUpload.file = new File("/Users/ashish.kumar/Desktop/productNeeote.pdf"); 
    invoiceUpload.fileName = new File ("productNote.pdf"); 
 
    invoiceObj.hash = hashForUdfUpdateApi;
    String invoiceUpdateStatus = invoiceObj.updateInvoice();

**Note**
File size to be uploaded shouldn't be exceeded to 2MB.
