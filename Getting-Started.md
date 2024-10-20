<h1><img src="https://craftypixels.com/placeholder-image/60x20/ec9704/ec9704"> Getting Started </h1>

ATTENTION: use exactly these settings (for this project), otherwise loading will be inconsistent 

### Set up the VisualWorks Source Image
#### 1. Get the latest [VisualWorks NC version]( https://www.cincomsmalltalk.com/main/try/ ) from Cincom.  
This is version 8.3 from July 2017. This version will be sufficient for PDFtalk. Newer versions will work equally well.

#### 2. Load parcels [StoreForPostgeSQL] (and [SUnitToo(ls)] for testing)  
`Parcel Manager > Popular`

#### 3. Check “Show bundle contents in load order”  
`System > Settings > Tools > Browser`  
![2_browsersettings](https://github.com/PDFtalk/.github/assets/60919434/2735eaa2-59bf-453b-a115-df3db3dc6fe7)


#### 4. Select “Load latest version…”  
`System > Settings > Store > Prerequisites`  
![1_storesettings](https://github.com/PDFtalk/.github/assets/60919434/6b1f2674-b6ef-4476-a8d3-d46bc73a8335)

#### 5. Set up access to the public store  
The source code is in Cincom's public store.
To connect to the repository, enter the following in the store connection dialog:  
```


Interface:   PostgresSocketConnection

Environment: store.cincomsmalltalk.com:5432_store_public

User name:   guest

Password:    guest

Table Owner: BERN
```

#### 6. Load PDFtalk  
`Store > Published Items`  
   + Bundle [PDFtalk Project]  
   + Package [Report4PDF] (and maybe [Report4PDF-test])

#### 7. Save your image  
Now all tests should pass, and all demos (PDF demoXXX) should work.

