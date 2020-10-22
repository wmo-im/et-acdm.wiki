A collection of "How to do" documents to help users with MetaData uploading into the OSCAR

# Quick Reference on How to Manually Modify/Create and Upload XML MD into the OSCAR DB

Note: Use the OSCAR test DB - https://oscardepl.wmo.int/surface/#/ 

## OSCAR Account (One Off)

1) Create OSCAR account (login details) - if not already done

## “Edit and Save” Station Details 

1) OSCAR Login
2) Use OSCAR search mechanism to retrieve station’s details and display it on the screen
3) Chose “Edit” option
4) Modify what you see on the screen 
5) Choose “Save” 

## “Download, Edit, Copy, Paste, Submit” of an Existing Station XML

1) Use OSCAR search mechanism to retrieve a station MD details 
2) Choose “Download” the XML
3) “Edit/Modify” the XML 
4) OSCAR Login->”Management”->”XML Submission”  
5) “Copy and Paste” modified XML into the Dialog Box
6) Click “Submit XML” 

## Manual XML MetaData Upload 
1) “Create” XML MD 
2) OSCAR Login->”Management”->”XML Submission” 
3) In the Dialog Box “Copy and Paste” your XML MD
4) Click “Submit XML”

# Quick Reference on How to use Open Source Software to Upload WIGOS Compliant XML MD into the OSCAR DB

PYOSCAR (https://github.com/wmo-cop/pyoscar)
Acknowledgment and Credit to: Tom Kralidis

Note: Use the OSCAR test DB - https://oscardepl.wmo.int/surface/#/ 

## One Off General Setup:

1) Download and Install Anaconda
2) Start Anaconda Navigator
3) Choose CMD PROMPT
4) pip install pyoscar
5) Create an OSCAR Account (Login Details) - if not already done
6) Create and Save Token (OSCAR Login->”Management”->”Mange Machine Access”->”Generate Token”) - If not already done

## XML MetaData Upload Using Single Command from CMD PROMT Line:

1) Start Anaconda Navigator
2) From Navigator Choose CMD PROMPT
3) pyoscar upload -x /Your/Path/to/wmdr.xml -at YOUR_API_TOKEN

NB 1: By default, the OSCAR database used is test database (DEPL) 
NB 2: For more info go to Read.me in Github (see above)

## XML MetaData Upload Using API (python script):

1) Start Anaconda Navigator
2) From Navigator Choose Spyder

### In your script:

1) from pyoscar import OSCARClient
2) client = OSCARClient()
3) #client = OSCARClient(api_token='your token, env='prod')
4) #(NB: default prod is test database set to DEPL)
5) client = OSCARClient(api_token='your token’)
6) #Running script in a directory where your xml file(s) are:

7) for filenm in os.listdir(os.getcwd()):
8)    if filenm.endswith(".xml"):
9)       with open(filenm) as fh:
10)        data = fh.read()
11)        response = client.upload(data)

# Quick Reference on How to Use Open Source Software to Convert YAML Format MetaData to WIGOS Compliant XML MetaData Format

PYGEOMETA (htt https://github.com/geopython/pygeometa)
Acknowledgment and Credit to: Tom Kralidis
 
## One Off General Setup

1) Download and Install Anaconda
2) Start Anaconda Navigator
3) Choose CMD PROMPT
4) pip install pygeometa

## YMAL to XML MetaData Conversion Using Single Command

1) Start Anaconda Navigator
2) From Navigator Choose CMD PROMPT
3) pygeometa generate-metadata --mcf=/your/path/to/file.yml --schema_local=wmo-wigos --output=some_file.xml
NB: For more details go to Read.me in Github (see above)

## YMAL to XML MetaData Conversion using API (python script)

1) Start Anaconda Navigator
2) From Navigator Choose Spyder
3) Your script 
#Run your script in a directory where your ymal file(s) are

1) from pygeometa.core import render_template
2) for filenm in os.listdir(os.getcwd()):
3)       if filenm.endswith(".yml"):
4)         xml_string = render_template('filenm', schema='wmo-wigos')
5)         with open('output.xml', 'w') as ff:
6)           ff.write(xml_string)

