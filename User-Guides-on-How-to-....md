A collection of "How to do" documents to help users with MetaData uploading into the OSCAR

# Quick Reference on How to Manually Modify/Create and Upload XML MD into the OSCAR DB

Note: Use the OSCAR test DB - https://oscardepl.wmo.int/surface

Note: Please consult the [OSCAR/Surface User Manual](https://library.wmo.int/index.php?lvl=notice_display&id=20824#.XaRg0a6Wapq), specifically the Annexes for the use of the OSCAR/Surface API.

## OSCAR Account Setup (One Off)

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

## Manual XML Metadata Upload 

1) “Create” XML MD 
2) OSCAR Login->”Management”->”XML Submission” 
3) In the Dialog Box “Copy and Paste” your XML MD
4) Click “Submit XML”

# Quick Reference on How to use Open Source Software to Upload WIGOS Compliant XML MD into the OSCAR DB

pyoscar (https://github.com/wmo-cop/pyoscar)
Acknowledgment and Credit to: Tom Kralidis

Note: Use the OSCAR test DB - https://oscardepl.wmo.int/surface

## One Off General Setup:

1) Download and Install Anaconda
2) Start Anaconda Navigator
3) Choose CMD PROMPT
4) `pip install pyoscar`
5) Create an OSCAR Account (Login Details) - if not already done
6) Create and Save Token (OSCAR Login->”Management”->”Manage Machine Access”->”Generate Token”) - If not already done

## XML MetaData Upload Using Single Command from CMD PROMT Line:

1) Start Anaconda Navigator
2) From Navigator Choose CMD PROMPT
3) `pyoscar upload -x /your/path/to/wmdr.xml -at YOUR_API_TOKEN`

NB 1: By default, the OSCAR database used is test database (`depl`) 
NB 2: For more info go to [README.md](https://github.com/wmo-cop/pyoscar/blob/master/README.md)

## XML Metadata Upload Using API (python script):

1) Start Anaconda Navigator
2) From Navigator Choose Spyder

### In your script:

```python
from pyoscar import OSCARClient
# (note: default OSCAR environment is `depl`)
client = OSCARClient(api_token='your token’)

# Running script in a directory where your xml file(s) are:

for filenm in os.listdir(os.getcwd()):
    if filenm.endswith(".xml"):
        with open(filenm) as fh:
            data = fh.read()
            response = client.upload(data)
```
# Quick Reference on How to Use Open Source Software to Convert YAML Format Metadata to WIGOS Compliant XML Metadata Format

pygeometa (https://github.com/geopython/pygeometa)
Acknowledgment and Credit to: Tom Kralidis
 
## One Off General Setup

1) Download and Install Anaconda
2) Start Anaconda Navigator
3) Choose CMD PROMPT
4) `pip install pygeometa`

## YAML to XML Metadata Conversion Using Single Command

1) Start Anaconda Navigator
2) From Navigator Choose CMD PROMPT
3) `pygeometa generate-metadata --mcf=/your/path/to/file.yml --schema_local=wmo-wigos --output=some_file.xml`
NB 2: For more info go to [README.md](https://github.com/geopython/pygeometa/blob/master/README.md)

## YMAL to XML MetaData Conversion using API (python script)

1) Start Anaconda Navigator
2) From Navigator Choose Spyder

### In your script in a directory where your ymal file(s) are:

```python
from pygeometa.core import render_template

for filenm in os.listdir(os.getcwd()):
    if filenm.endswith(".yml"):
        xml_string = render_template('filenm', schema='wmo-wigos')
        with open('output.xml', 'w') as ff:
            ff.write(xml_string)
```

# DRAFT Guide to Manually Modify/Create and Upload XML MD into the OSCAR DB

OSCAR Account (One Off)
1 Create an OSCAR account (login details) if not already done
“Edit and Save” Station Details 

1 Use OSCAR search mechanism to retrieve a station MD details to display it on the screen
2 Chose “Edit” option
3 Modify what you see on the screen 
4 Save the result 

“Download, Edit, Copy, Paste, Submit” of an Existing Station XML 

1 Use OSCAR search mechanism to retrieve a station MD details 
2 “Download” the XML
3 “Edit” the XML
4 Login->”Management”->”XML Submission”  
5 “Copy and Paste” modified XML into the Dialog Box
6 Click “Submit XML” 

Manual XML MetaData Upload 
1 “Create” XML MD 
2 Login->”Management”->”XML Submission” 
3 In the Dialog Box “Copy and Paste” your XML MD
4 Click “Submit XML”

# DRAFT Guide to use Open Source Software to Upload XML MD into the OSCAR DB

PYOSCAR (https://github.com/wmo-cop/pyoscar)
Acknowledgment and Credit to: Tom Kralidis
 
One Off General Setup:
1 Download and Install Anaconda
2 Start Anaconda Navigator
3 Choose CMD PROMPT
4 pip install pyoscar
5 Create the OSCAR Account (Login Details) if Not Already done
6 Create and Save Token (Login->”Management”->”Mange Machine Access”->”Generate Token”) if not already done

XML MetaData Upload Using Single Command from CMD PROMT Line:
1 Start Anaconda Navigator
2 From Navigator Choose CMD PROMPT
3 pyoscar upload -x /Your/Path/to/wmdr.xml -at YOUR_API_TOKEN
NB: By default, the OSCAR database used is test database (DEPL) 
NB: For more info go to Read.me in Github (see above)

XML MetaData Upload Using API (python script):
1 Start Anaconda Navigator
2 From Navigator Choose Spyder
3 In your script 
from pyoscar import OSCARClient
client = OSCARClient()
#client = OSCARClient(api_token='your token, env='prod')
#(NB: default prod is test database set to DEPL)
client = OSCARClient(api_token='your token’)
# Running script in a directory where your xml file(s) are
for filenm in os.listdir(os.getcwd()):
    if filenm.endswith(".xml"):
            with open(filenm) as fh:
            data = fh.read()
            response = client.upload(data)

# DRAFT “OSCAR User Registration Procedure for MetaData Handling”

To register and get an OSCAR account (login credentials) with an appropriate level of access rights, e-mail:
Dr Oksana Tarasova (GAW Head): otarasova@wmo.int
and cc to:
Dr Stoyka Netcheva: snetcheva@wmo.int
Drasko Vasiljevic: dvasiljevic@wmo.int
Dr Joerg Klausen: Joerg.Klausen@meteoswiss.ch 
Lucia Cappelletti: Lucia.Cappelletti@meteoswiss.ch
Providing the following information:
•	Title:
•	First Name: 
•	Middle Name:
•	Surname:
•	E-mail:  
•	Data Centre Name:
•	Country of the Data Centre:
•	Organisation Hosting the Data Centre:
•	Signed contract with the WMO details (e.g. MoU number and date): 
•	Capacity: “Program Focal Point”/”Contact Point”
•	“OSCAR/Surface Web Forms (GUI)” (“Edit and Save”) Access Right: Yes/No (Only Applicable for the “Program Focal Point”) 
•	“Machine User” (Token XML Upload): Yes/No
Note 1: More than one person can be “Program Focal Point” for a Program/Network, one single person can also be “Program Focal Point” for more than one Program/Network. A “Program Focal Point” cannot delegate his/her rights to somebody else in the application. A request to Oksana is needed.
Note 2: Nominated “Program Focal Point” and accepted by Oksana can get both the “OSCAR/Surface Web Forms (GUI)” (“Edit and Save”) and “Machine User” (Token XML Upload) access rights by indicated so on the form above. The “Copy/Paste/Submit” of an XML access right is given by default.
Note 3: Nominated “Contact Point” and accepted by Oksana can get the “Machine User” (Token XML Upload) access right by indicated so on the form above. The “Copy/Paste/Submit” of an XML access right is given by default.

















