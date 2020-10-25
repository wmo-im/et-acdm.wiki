# Collection of Useful Info for the OSCAR MetaData Understanding and Handling (Drasko Vasiljevic)
1. Personal Notes: Steps Taken During Environment Setup and Use of WMO (Timo’s) MD Handling Examples
2. WDCs and CDCs Contact List
3. Useful Links
4. (Stoyka Netcheva & Drasko Vasiljevic) OSCAR Video Tutorials

-----------------------------------------------------------------------------------------------------------------------------------

# Personal (Drasko Vasiljevic) Notes: Steps Taken During Environment Setup and Use of WMO (Timo’s) MD Handling Examples

WMO (Timo's) examples are in GitHub can be found: https://github.com/kurt-hectic/wmo-api-webinar.git

## Setup

1. Download and Install Anaconda 
2. Download and Install GIT (With Timo’s guidance I have done it; I do not know where exactly it is), however:

- Searching on my laptop for GIT, I find GIT CMD App, GIT GUI and GIT Bash
- Choosing GIT CMD App there are several options: Open (opens CMD terminal C:\Users\drale> and if you type git you get usage: git […..])
- Choosing “Open File Location” I see the path: Microsoft > Windows > Start Menu> Programs > Git: Git Bash, Git CMD and Git GUI
- Would like to try Git GUI 
- I do not have Github.

3. Cloning Timo’s setup:

- Go https://github.com/kurt-hectic/wmo-api-webinar/ and choose **Clone** or **Download** and then either **Open** in **Desktop** or **Download ZIP** options (I may have done both). And it was stored in my Documents.
Anyhow, in doing so I created 1 or more **wmo-api-webinar** copies in my Documents, which later I got rid of (do not know when exactly in this process)
Back to CMD Terminal, cd to Documents/wmo-api-webinar/master and execute **pip install -r requirements.txt** (to get libs and it worked).
While in the Documents/wmo-api-webinar/master dir, tried executing git remote and it failed. It may be at this stage I got rid of the multiple dirs..
- Cd to Documents, 
- I now went for HTTPS cloning (?)  (link: https://github.com/kurt-hectic/wmo-api-webinar.git). That is the 3rd option.
On the CMD line execute:  **git clone https://github.com/kurt-hectic/wmo-api-webinar.git**
and sub directory Documents/wmo-api-webinar was created. All Timo’s staff is there.

4. Tips:
- To update my version from Timo’s use: **git pull**
- To get (newer) development version as it was needed to run Example #4
**pip install git+git://github.com/kurt-hectic/oscar-client.git@develop**
-	
## Running (Emulating) Timo's Examples

1. Launched ANACONDA Navigator and via Environments>base(root) started Jupyter Notebook. Navigated to Documents/wmo-api-webinar where I could see Timo’s files and examples. 

2. Running Timo’s Examples (I created Token earlier via OSCAR):

-  Example #0 (Simple API upload): executed cell by cell and it worked (see output below):

uploaded ok, but with warnings. new id 47483 log The list below is organized by section header and shows exceptions/issues â if any â that may have resulted from the processing of the XML (NB: Section headers are always displayed). # Facility with identifier "0-20000-0-teststationblog" REF_5: ReferenceType for "facility/programAffiliation/programAffiliation xlink:href" with URL "http://codes.wmo.int/wmdr/GOS2" could not be found. Information for "facility/programAffiliation" is discarded.

-  Example #1 (Changed Stations): executed cell by cell and it worked (see output below):

ADAMCLISI was modified on 2020-01-19 00:02:00 ADJUD was modified on 2020-01-19 00:02:00 ALBA IULIA was modified on 2019-01-24 00:12:00 ALEXANDRIA was modified on 2019-01-26 00:09:00 APA NEAGRA was modified on 2020-01-19 00:02:00 ARAD was modified on 2019-01-26 00:09:00 BACAU was modified on 2020-01-19 00:02:00 BACLES was modified on 2020-01-19 00:02:00 BAIA MARE was modified on 2019-01-19 00:12:00 BAILE HERCULANE was modified on 2019-01-26 00:09:00 BAILESTI was modified on 2020-01-19 00:02:00 BAISOARA was modified on 2019-01-19 00:12:00 BALEA LAC was modified on 2019-01-08 00:08:00 BANLOC was modified on 2019-01-19 00:12:00 BARAOLT was modified on 2019-01-19 00:12:00 BARLAD was modified on 2020-01-19 00:02:00 BARNOVA was modified on 2019-01-19 00:12:00

-  Example #2 (Re-Create Volume A): Not tried yet.

-  Example #3 (Update Stations): While executing cell by cell: it could not find jellyfish lib. Timo suggested piping it (pip install jellyfish) which I did. It continued running but failed at the very end when saving. It looks I do not have authorisation (see below):
updating station 0-20000-0-10505
validates ok
INFO:oscar_lib.oscar_client:Access not granted (401) error
INFO:root:uploaded original XML to set gml:id. Status: AUTH_ERROR

Exception                                 Traceback (most recent call last)
<ipython-input-29-fd95dca9b421> in <module>
     21 
     22 
---> 23     station.save(client)
     24     print("saved",wigos_id)
     25 

~\anaconda3\lib\site-packages\oscar_lib\station.py in save(self, client, override_doublesave)
    232 
    233             if not status in ['SUCCESS_WITH_WARNINGS','SUCCESS']:
--> 234                 raise Exception("error saving original XML ({})".format(status))
    235 
    236         new_xml = str(self)

Exception: error saving original XML (AUTH_ERROR)

-	Example #4 (Create Stations): executed cell by cell and it failed very early in the setup (see below):

ImportError Traceback (most recent call last)
<ipython-input-1-cc4700d5a745> in <module> 
10 import re 
11 
---> 12 from oscar_lib import OscarClient, Station, OscarGUIClient 
13
14 import pkg_resources # part of setuptools
ImportError: cannot import name 'OscarGUIClient' from oscar_lib' (C:\Users\drale\anaconda3\lib\site-packages\oscar_lib\__init__.py)

-----------------------------------------------------------------------------------------------------------------------------------


# (Drasko Vasiljevic) WDCs and CDCs Contact List

1. WDCGG (Greenhouse Gases)–Tokyo/Japan: Mr KINOSHITA Atsuya;
a-kinoshita@met.kishou.go.jp
Additional contact from Lucia (mail 21/4/20 1:26PM):  Keiko Makiyama, makiyama@met.kishou.go.jp 
2. WRDC (Radiation)–St Petersburg/Russia: Dr Anatoly Tsvetkov (WRDC Head), anatoly.tsvetkov@mail.ru , tsvetkov@main.mgo.rssi.ru , wrdc@main.mgo.rssi.ru
3./4. WDCRG (Reactive Gasses)&WDCA (Aerosol) –Oslo/Norway: Dr Markus Fiebig (Senior Scientist) , markus.fiebig@nilu.no and Dr Kjetil Tørseth (Department Director) , kt@nilu.no 
5. WOUDC (Ozone and UV Radiation)–Toronto/Canada: Mr Tom Kralidis (Senior Systems Scientist), tom.kralidis@canada.ca 
6. WDCPC (Precipitation Chemistry)–USA: Lehmann, Christopher MB, clehmann@illinois.edu
Collocated with NADP (National Atmospheric Deposition Program) which has several networks. 
7. SHADOZ (Southern Hemisphere Additional Ozonesondes), 
SHADOZ contact: Debra E. Kollonige (Data Manager), debra.e.kollonige@nasa.gov and Anne M. Thompson (Head and co-Chair of NDACC ), anne.m.thompson@nasa.gov
Further Contacts: Martine De Mazière (co-Chair of NDACC), Martine.DeMaziere@bira-iasb.oma.be
Ryan M. Stauffer (QC/QA): ryan.m.stauffer@nasa.gov Jeannette.Wild@noaa.gov 
8. NDACC (Network for the Detection of Atmospheric Composition Change): Contact : Dr Gao Chen (NASA Physical Scientist, NDACC data centre aircraft studies), gao.chen@nasa.gov 
9. MPLNET (The NASA Micro Pulse Lidar Network)/EARLNET/GALION (GAW Aerosol Lidar Observation Network) Dr Ellsworth Judd Welton (GALION Chair), Ellsworth.J.Welton@nasa.gov
10. LALINET (ALINE) - Latin America São Paulo- Brazil: Dr Eduardo Landulfo, elandulf@ipen.br ; landulfo@gmail.com
11. INDAAF - INDAAF (Africa) International Network to study Deposition and Atmospheric: Dr Corinne Gally-Lacaux, lacc@aero.obs-mip.fr , corinne.galy-lacaux@aero.obs-mip.fr
12. CASTNET (Clean Air Status and Trends Network) – EPA (Environment Protection Agency, HQ Washington DC):  /i at CAMD Puchalski.Melissa@epa.gov
Tel: 202-343-9159; https://www.epa.gov/castnet
13. TCCON (CO2)- TOTAL CARBON COLUMN OBSERVING NETWORK/CALTEC -  NASA (NDACC-Network for the Detection of Atmospheric Composition Change): Dr Dietrich Feist (TCCON Deputy Chair for Africa & Europe): d.feist@lmu.de
14. CAPMON - Environment and Climate Change Canada (ECCC): Bill Sukloff: bill.sukloff@canada.ca and Dr Amanda Cole (Boss) amanda.cole@canada.ca
15. EANET (Acid Deposition Monitoring Network in East Asia): Keiichi Sato, ksato@acap.asia
private e-mail: vzq13106@nifty.ne.jp
16. SKYNET – International SKYNET Data Center (ISDC):
The SKYNET is a ground-based radiation observation network dedicated to aerosol-cloud-solar radiation interaction researches: Terry Nakajima,    terry-nkj@nifty.com; Web site skynet-isdc@skynet-isdc.org
17. ICOS (Integrated Carbon Observation System)–Lund/Sweden:  Alex Vermuelen (Manager), alex.vermeulen@nateko.lu.se
18. IMPROVE (AOD-Aerosol Optical Depth) – USA: Dr. Bret Schichtel, Colorado State University, Schichtel@cira.colostate.edu

-----------------------------------------------------------------------------------------------------------------------------------

# Useful Links

## WIGOS Learning Portal:  https://etrp.wmo.int/course/view.php?id=146&section=1; with 4 sections:

1. WIGOS General
2. OSCAR/Surface
3. WDQMS and RWC
4. Regular Webinars on OSCAR/Surface and WDQMS (in particular Webinar#1, Webinar#12 and Webinar#13)
5. Other Relevant Learning Material

## WMO Integrated Observing System (WIGOS): https://community.wmo.int/activity-areas/wigos

And expand an appropriate section, in particular "WIGOS Tools" and "Capacity Development" 

-----------------------------------------------------------------------------------------------------------------------------------

# (Stoyka Netcheva & Drasko Vasiljevic) OSCAR Video Tutorials

-----------------------------------------------------------------------------------------------------------------------------------

| ---- | --- | --- |
| Sq No | WDC\CDC | Replay |
| ---- | --- | --- |

1 |	WDCGG	Dear Drasko-san 

I am sorry for the very delay in responding you. But the reorganization of JMA took place on October 1, and the work has been delayed due to response. 
In addition, JMA will relocate in about two months. 

We appreciate your patience as the work might take some time. 

2	WRDC	No
3/4	WDCA/WDCRG	No
5	WOUDC	Hi Drasko: for WOUDC, we are still working on outputting WIGOS metadata with observations, and are at
the stage of forming the WIGOS metadata output.
 
Tom

6 	WDCPC	No
7 	SHADOZ	Dear Drasko,
 
Apologies for not responding sooner to your emails, but I’ve had several other deadlines for SHADOZ recently. 
 
At the end of this week, I can respond to the survey that you previously sent if you’d still like that.  Also, I do plan to carry on with doing a text edit on a station metadata file at the end of this week.  I’d like to pass along to you perhaps for checking.
 
If I run in to any problems, I will let you know.
 
Thanks for checking in with me.
 
Debra.

8	NDACC	Hi Drasko,
 
I have been busy partially due to ET-ACMQ meeting.  I plan to transfer Judd’s code to a spreadsheet and start to fill the entries.  I will let you know where I run into issues.
I will try to send you something by this Friday.
 
Sorry!
 
Gao

9 	MPLNET	Drasko
 
As of August 2020, I was able to develop a metadata template in json format that contains my MPLNET metadata relevant to OSCAR. This template is used as input to a program I wrote in IDL that converts the json information into a WIGOS XML file. I also have IDL based code that is capable of uploading the XML file to OSCAR using their API.
 
Problems:
1.	There remains an issue dealing with timePeriod elements in the observations. I documented this during our last telecon. There were numerous other related issues that have been resolved. While this lingering issue may seem minor, it still results in inaccurate/confusing changes to the OSCAR data base if my XML files were uploaded. This problem needs to be fixed by the OSCAR team before I can upload any files. I have been waiting to hear.
2.	I have also documented numerous problems with the mapping of OSCAR requirements (from RRR) to the code lists used within OSCAR. In addition, there are problems with some of the requirements and code lists on their own. Most of the problems I’ve reported have not been addressed, and others seem to have begun being addressed but I have no idea of the status. These are serious issues that affect the quality and utility of the information in OSCAR.
3.	Over the summer, I was informed that the OSCAR system was being upgraded to a new version/release. I have not been provided any details of the new release and what is different, how it works, etc… The only thing I was told was that the use of gml IDs was being greatly expanded. This requires that I do extensive editing of my IDL XML code to accommodate the new system. I cannot do this without information on the new system. I do not even know if the new system is operational yet. Given the amount of work I had already put into figuring out OSCAR/WIGOS and making the code/programs (5-6 months), I am not willing to put more time into another edit of my code until the OSCAR team can stabilize their system and fix the various issues I’ve already raised.
 
General Comment:
If the validity and usefulness of the OSCAR database is important to the GAW program, then serious attention to these issues is required from GAW leadership. The MeteoSwiss answer seems to be to have myself and other experienced external users act as advisors and helpers for other groups to import and maintain their data. MeteoSwiss built and operates OSCAR. This is their job, not mine. I’m not funded to do this. As head of a GAW contributing network, I’m asked to provide my metadata to OSCAR. That is the only reason I’ve put so much time into this effort. I will not put more time into chasing down internal OSCAR problems and trying to fix them. Again, this is MeteoSwiss job. At this point, I would recommend that no contributing network spend time trying to update OSCAR until it actually works (and using it is much easier).
 
Thanks,
 
— Judd

10	LALINET	Hi Drasko,
 
After contacting Judd Welton, I have learned from him how to start the xml submission process and me and Alex will try to upload the network station metadata in following 2 months.
My best regards
Eduardo Landulfo

11	INDAAF	Dear Oscar
To be honnest I am worried about this task beacuse a lack of time.
However, I have well understood the importance of such an issue as I have attend the conference of G. Carmichael on the new GAW WMO structuration and I am also nomminated in the SAG TAD as well as in the steering committee of the service MMF TAD, and I am aware about the importance of global database. And I had these previous weeks important tasks in this context.
Be sure that as soon as possible, I will involve someone of the INDAAF project in this task. I really think to begin this job in two weeks with G. ossohou as soon as he finished the resubmission of a paper.
At that time, it will be possible that we need to contact you to remember how to enter in the OSCAR database and perhaps to help in modification process.
The INDAAF project represents a regional network and a quite small number of permanent people, so I hope that you understand this delay.
Regards
Corinne
12 	CASTNET	Hi Drasko,
 
Sorry for the delay in emailing you. I was able to create an xml file using the manual method (clicking through the different options for 1 site). I was going to use that to try to create a batch file from the information we have in our database for all sites, but I’ve just been really busy. I have brought my colleague, Tim Sharac, in to help. We will keep this on the to-do list and let you know as we start working on this if we have any questions.
 
Melissa

13	TCCON	No
14	CAPMON	No
15 	EANET	No
16 	SKYNET	Dear Drasko,
cc. Dr. Nishizawa,

I think we already submitted the query answer by Dr. Nishizawa of ISDC.

terry

17 	ICOS	No
18	IMPROVE	Hi Drasko,
 
Derek is beginning to update the metadata from the IMPROVE optical monitoring network in the OSCAR database.  However, he is finding it very time consuming and we are not sure when it will be completed.
 
Regards,
Bret































