This page keeps track of the progress of each court and its scraper. It is broken into three sections:

 - Federal and Tribal Courts
 - State and Territorial Courts
 - Technique Notes

This page is a wiki. Please feel free to edit it as you work.


# Federal and Tribal Courts #
## Federal District Courts ##
* Most Federal District Courts are going to be handled by the WrittenOpinions report provided by PACER.
* However, some District Courts have an opinions page that may be preferable or contain different material.
* We'll list those here:
* [District Court of D.C.](https://ecf.dcd.uscourts.gov/cgi-bin/Opinions.pl?2014) (2014 page; set up a year variable in main scraper)
* [District Court of D.C.](https://ecf.dcd.uscourts.gov/cgi-bin/Opinions.pl?) (everything for backscraper)
* Additional district courts can be found on [Brian's Wiki](http://people.ischool.berkeley.edu/~bcarver/mediawiki/index.php/Federal_District_Court_Opinions).

## Federal Courts of Special Jurisdiction
* [Patent Trial and Appeal Board](http://www.patentboardferret.com/decisions)
* [U.S. GAO](http://www.gao.gov/legal/index.html)
* [Merit Systems Protection Board (Precedential)](http://mspb.gov/decisions/precdec.htm) and [Non-precedential](http://mspb.gov/decisions/nonprecdec.htm)
* [U.S. Court of Appeals for the Armed Forces](http://www.armfor.uscourts.gov/newcaaf/opinions.htm) **DONE**
**[U.S. Army Court of Criminal Appeals](https://www.jagcnet.army.mil/8525749F007224E4)
**[U.S. Navy-Marine Corps Court of Criminal Appeals](http://www.jag.navy.mil/courts/opinion_archive.htm)
**[U.S. Coast Guard Court of Criminal Appeals](http://www.uscg.mil/Legal/cca/Court_of_Criminal_Appeals_Opinions/Year2013/Year2013.asp)
**[U.S. Air Force Court of Criminal Appeals](http://afcca.law.af.mil/content/opinions.php%3Ftabid=3.html)
* [Judicial Panel On Multidistrict Litigation](http://www.jpml.uscourts.gov/) (will need to use PACER as filing date not available otherwise)
* [U.S. Court of Appeals for Veterans Claims](http://www.uscourts.cavc.gov/) **DONE** (except annual [zip files of opinions](http://www.uscourts.cavc.gov/research_court_cases/ArchivePanelJudgeDecisions.cfm) from 1989-1999 without metadata which are also available.)
* [U.S. Court of Federal Claims](http://www.uscfc.uscourts.gov/) **DONE**
* [U.S. Court of International Trade](http://www.cit.uscourts.gov/) **DONE**
* [U.S. Tax Court](http://www.ustaxcourt.gov/) **DONE**


## Federal Bankruptcy Appellate Panels
* [1st Cir. BAP](http://www.bap1.uscourts.gov/index.php?p=opnall) The only way to get date of opinion publication is to use their [search interface](http://www.bap1.uscourts.gov/index.php?p=opnsearch) and to ensure you get less than the max of 200 results, enter "96" "97" "98" ... "11" "12"... in the "Case number begins with" field. Unfortunately these searches do not create a stable URL.
* [8th Cir. BAP](http://www.mow.uscourts.gov/bankruptcy/opinions/bap.html) We already get these opinions from the regular 8th Cir. page, but they are not clearly designated as BAP opinions there, so this page could be used to identify which 8th Cir. opinions are BAP opinions.
* [9th Cir. BAP](http://www3.ce9.uscourts.gov/web/bap.nsf/by%20Date?OpenView) Seems their new opinions are (also?) on [this part of the ca9 site](http://www.ca9.uscourts.gov/bap/). **DONE**
* [10th Cir. BAP](http://www.bap10.uscourts.gov/decisions.php) (poor metadata; only lists case number, does not provide case name or date; they do have a [plain text file](http://www.bap10.uscourts.gov/opinions/new/files.bbs) that appears to provide this metadata for at least the most recent case, maybe the most recent week, not clear, and by surfing directories one could get a "modified date" that is probably the opinion date, but who knows, and even then you'd still have no case name.)


## Administrative Boards
* [Board of Patent Appeals and Interferences](http://www.uspto.gov/ip/boards/bpai/decisions/prec/index.jsp) (precedential)
* [Board of Veterans' Appeals](http://www.index.va.gov/search/va/bva.html)
* [Board of Immigration Appeals](http://www.justice.gov/eoir/vll/intdec/lib_indecitnet.html)

## Tribal Courts
* [Assiniboine & Sioux](http://indianlaw.mt.gov/fortpeck/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Cherokee Nation](http://www.cherokeecourts.org/SupremeCourt/SupremeCourtCaseInformationandOpinions.aspx) Multiple pages appears to cover decades of Judicial Appeals Tribunal and Supreme Court Opinions 
* [Confederated Salish & Kootenai](http://indianlaw.mt.gov/salishkootenai/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Crow](http://indianlaw.mt.gov/crow/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Grand Ronde](http://www.grandronde.org/archives/) (Javascript-based file folder system)
* [Ho-Chunk Nation](http://www.ho-chunknation.com/?PageId=28) (image-based pdfs)
** [Ho-Chunk Nation Supreme Court](http://www.ho-chunknation.com/?PageId=108)
** [Ho-Chunk Nation Trial Court](http://www.ho-chunknation.com/?PageId=115)
*** [Ho-Chunk Nation Trial Court Redistricting and Reapportionment Cases](http://ho-chunknation.com/?PageId=211)
* [Oneida Reporter](http://www.oneidanation.org/government/page.aspx?id=5096) (1992-2008) [Oneida Trial and Appellate Opinions](http://www.oneidanation.org/government/page.aspx?id=4808) (2009-2010)
* [Tribal Court Clearinghouse](http://www.picosearch.com/cgi-bin/ts.pl?keyword=&go.x=0&go.y=0&index=130686&calln=2&query=court&opt=ANY) (2700+ opinions can be found searching for 'court')
* more...

## Military Court
* [U.S. Army Court of Criminal Appeals](https://www.jagcnet.army.mil/ACCAOpinions#) (Opinions, Memorandum Opinions, and Summary Dispositions)
* [Navy-Marine Corps Court of Criminal Appeals](http://www.jag.navy.mil/courts/opinion_archive.htm)
* [U.S. Air Force Court of Criminal Appeals](http://afcca.law.af.mil/content/opinions.php%3Ftabid=3.html)
* [Coast Guard Court of Criminal Appeals](http://www.uscg.mil/legal/cca/Court_of_Criminal_Appeals_Opinions/Court_of_Criminal_Appeals_Opinions.asp)
* [Armed Services Board of Contract Appeals](http://www.asbca.mil/Decisions/decisions2014.html)

# State and Territorial Courts #
## State Appellate Courts ##
* [List of links](http://www.appellatecourtclerks.org/links.html)
* [Another good list of links](http://www.ncsc.org/Information-and-Resources/Browse-by-State/State-Court-Websites.aspx)

## Status of State Courts ##

* Alabama - TODO (hard) - **DONE**
* [Alaska](http://www.courtrecords.alaska.gov/webdocs/opinions/sp.htm) - **DONE**
    * xpath examples of child, descendant, following-sibling
    * Multiple opinions listed under a single date
    * Assumes precedential
* [Arizona](http://www.azcourts.gov/opinions/SearchOpinions.aspx?year=2013&court=999) - **DONE**
    * Titlecase used on case_names field
    * xpath examples of `'contains @id'`
    * Arizona Court of Appeals
         * [Division 1](http://www.azcourts.gov/opinions/SearchOpinionsMemoDecs.aspx?court=998) **DONE**
         * [Division 2](https://www.appeals2.az.gov/ODSPlus/recentDecisions2.cfm) - TODO (Brian and Deb worked on this but ultimately could not figure it out. Would get fewer old opinions, but a more reasonable page by using [their RSS feed](http://www.appeals2.az.gov/AZAppealsFeed.xml).)
    * [Arizona Tax Court](http://www.superiorcourt.maricopa.gov/SuperiorCourt/TaxCourt/decisions.asp) TODO
* [Arkansas](http://opinions.aoc.arkansas.gov/WebLink8/Browse.aspx?startid=40626) - **DONE**
    * Titlecase used on judges field
    * xpath examples all use `@class=`
    * HTML Element converted to string
    * Assumes precedential
    * Court of Appeals merely points to different URL
* [Arkansas Court of Appeals](http://opinions.aoc.arkansas.gov/weblink8/Browse.aspx?startid=39308) - **DONE**
    * Extends ark.py
* [California](http://www.courtinfo.ca.gov/cgi-bin/opinions-blank.cgi?Courts=S) - **DONE**
    * RegEx used for case_names
    * Replaces abbreviation of 'People' in case_names
    * Handles multiple date formats
    * Assumes precedential
    * Courts of Appeal scrapers just add 'division' metadata
    * Separate page for non-precedential opinions assumes non-precedential
* [California Court of Appeals w/various divisions](http://www.courtinfo.ca.gov/cgi-bin/opinions-blank.cgi?Courts=A) - **DONE**
* Colorado - **DONE**
    * Court-provided pdf announcement difficult to work with
    * Contact in mid-2013 yielded no change
    * Need to use [state bar page](http://www.cobar.org/opinions/index.cfm?courtid=2)
    * State Bar page for [Court of Appeals](http://www.cobar.org/opinions/index.cfm?courtid=1) **TODO but HARD** (Check with Mike if you want to work on this one.)
* [Connecticut](http://jud.state.ct.us/external/supapp/aro.htm#Supreme) - **DONE**
    * Daily page + annual archive TODO
    * Archive pages list multiple opinions under one date; see Alaska for example scraper.
* [Delaware Supreme Court](http://courts.delaware.gov/opinions/list.aspx?ag=supreme%20court) - **DONE**
* Delaware Lower Courts - **DONE**
* [District of Columbia](http://www.dccourts.gov/internet/opinionlocator.jsf)  - **DONE**
* [Florida](http://www.floridasupremecourt.org/decisions/opinions.shtml)  - **DONE**
    * Lists multiple opinions under each date (see alaska)
    * Many opinions are accompanied by revised opinions or separate orders that are not hyperlinked with their case name. Somewhat similar to padding strategy in /federal/district/dcd could be used.
* [Georgia](http://www.gasupreme.us/sc-op/index14.php)  - **DONE**
    * Appears to be hand-written HTML with numerous mistakes that make accurate parsing a challenge.
* [Georgia Appeals Court](http://www.gaappeals.us/docketdate/)
    * May require a POST, otherwise looks easy.
* [Hawaii](http://www.courts.state.hi.us/opinions_and_orders/opinions/2013/) - **DONE**
* [Hawaii Appellate](http://www.courts.state.hi.us/opinions_and_orders/opinions/%s/index.html) - **DONE**
* Idaho - **DONE**
    * [Idaho Civil](http://www.isc.idaho.gov/appeals-court/sccivil) - **DONE**
    * [Idaho Criminal](http://www.isc.idaho.gov/appeals-court/sccriminal) - **DONE**
    * [Idaho Court Appeals Civil](http://www.isc.idaho.gov/appeals-court/coacivil) - **DONE**
    * [Idaho Court Appeals Criminal](http://www.isc.idaho.gov/appeals-court/coacriminal) - **DONE**
    * [Idaho Unpublished](http://www.isc.idaho.gov/appeals-court/coaunpublished) - **DONE**
* [Illinois Supreme](http://www.state.il.us/court/Opinions/recent_supreme.asp) - **DONE**
* [Illinois Appeals](http://www.state.il.us/court/Opinions/recent_appellate.asp) - **DONE**
* [Indiana Supreme](http://www.in.gov/judiciary/opinions/archsup.html) - **DONE**
* [Iowa Supreme](http://www.iowacourts.gov/About_the_Courts/Supreme_Court/Supreme_Court_Opinions/index.asp)  - **DONE**
    * Releases opinions on Fridays and makes a separate page for each release date.
* [Iowa Appeals](http://www.iowacourts.gov/About_the_Courts/Court_of_Appeals/Court_of_Appeals_Opinions/index.asp)  - **DONE**
* [Kansas Supreme and Appellate](http://www.kscourts.org/Cases-and-Opinions/opinions/default.asp)  - **DONE**
* [Kentucky Supreme and Appellate](http://apps.courts.ky.gov/supreme/sc_opinions.shtm) - **DONE**
    * This uses the venerable dtsearch on the backend, which will return everything if you search for 'xfirstword'. Unfortunately, the name of the case is not included in this, making it nearly useless. Good news! You can get the case name from a separate system! 
* [Louisiana](http://search.lasc.org/advanced_search.htm) - **DONE**
    * Only provides results by search query, but a complete result set can be found with the following query: "court OR louisiana OR facts OR page OR district OR circuit OR state OR see". Those are among the top non-stopwords in CourtListener
* [Maine](http://www.courts.maine.gov/opinions_orders/supreme/publishedopinions.shtml) - **DONE** 
    * Backscrapers to 1997 possible, but errors in handwritten HTML requires attention
* [Maryland](http://www.mdcourts.gov/cgi-bin/indexlist.pl?court=both&year=2014&order=bydate&submit=Submit) - **DONE**
* [Maryland Court of Special Appeals](http://www.mdcourts.gov/cgi-bin/indexlist.pl?court=cosa&year=2014&order=bydate&submit=Submit) - ** DONE**
* [Massachusetts](http://www.massreports.com/slipops/redirect.aspx?location=sjcopinions) - **DONE**
* [Michigan](http://courts.mi.gov/opinions_orders/opinions_orders/Pages/default.aspx?SearchType=4&Status_Advanced=sct&FirstDate_Advanced=7%2f1%2f1996&LastDate_Advanced=3%2f1%2f2013) - **DONE**
* Minnesota - **DONE**
    * Source can be [this](http://mn.gov/lawlib/archive/index.html) or [this](http://www.mncourts.gov/?page=230) (research needed).
    * [Oral arg videos](http://www.tpt.org/courts/)
* [Mississippi](http://courts.ms.gov/scripts/websiteX_cgi.exe/GetOpinion?Year=2014&Court=Supreme+Court&Submit=Submit) - **DONE**
    * Completed by Raymond Yee
    * Uses date-based URLs and beginning of year files.
* Missouri - **DONE**
    * [Supreme Court](http://www.courts.mo.gov/page.jsp?id=12086&dist=Opinions%20Supreme&date=all&year=2013#all)
    * [Court of Appeals](http://www.courts.mo.gov/page.jsp?id=12086&dist=Opinions&date=all&year=2013#all)
    * Completed by Ben Cassidy
    * Uses date-based URLs
* Montana - **DONE**
    * Has extremely long URL. See file for details.
    * Completed by mlr
* [Nebraska](http://supremecourt.ne.gov/sc/opinions/$DATE) - **DONE**
* [Nebraska Court of Appeals](http://supremecourt.ne.gov/coa/opinions/2013-06-18) - **DONE**
* [Nevada](http://www.nevadajudiciary.us/index.php/advance-opinions) **DONE**
* [New Hampshire](http://www.courts.state.nh.us/supreme/opinions/2014/index.htm) - **DONE**
    * Contains a fragment of code, but nothing to get excited about.
* [New Jersey Published](http://www.judiciary.state.nj.us/opinions/index.htm) - **DONE**
    * Uses dynamic XPath queries to vary the scrapers for this and the NJ Super Ct scraper
* New Jersey Unpublished
* [New Jersey Super Court Appellate Division](http://www.judiciary.state.nj.us/opinions/index.htm) - **DONE**
* [New Mexico](http://www.nmcompcomm.us/nmcases/NMSCSlip.aspx) - **DONE**
* [New Mexico Court of Appeals](http://www.nmcompcomm.us/nmcases/NMARYear.aspx?db=car&y1=%s&y2=%) - **DONE**
* [New York](http://www.courts.state.ny.us/ctapps/decisions.htm) - **DONE**
* [North Carolina](http://appellate.nccourts.org/opinions/?c=sc&year=2014) - **DONE**
* [North Dakota](http://www.ndcourts.gov/opinions/month/May2014.htm) - **DONE**
    * Shows how two example files can be used for extensive testing.
* [North Dakota Court of Appeals](http://www.ndcourts.gov/opinions/month/May2014.htm) - **DONE**
* [Ohio](http://www.sconet.state.oh.us/ROD/docs/default.asp?Page=1&Sort=docdecided%20DESC&PageSize=25&Source=0&iaFilter=2012&ColumnMask=669) - **DONE**
* [Oklahoma](http://court-url.gov/some-path.html) - **DONE**
* [Oregon](http://www.publications.ojd.state.or.us/Pages/OpinionsSC.aspx) - **DONE**
* [Pennsylvania](http://www.pacourts.us/courts/supreme-court/court-opinions/) - **DONE**
* [Rhode Island](http://www.courts.ri.gov/Courts/SupremeCourt/Opinions/Opinions%20%282012-2013%29.aspx) - **DONE**
* [South Carolina](http://www.judicial.state.sc.us/opinions/indexSCPub.cfm?year=2014&month=06) - **DONE**
* [South Dakota](http://www.sdjudicial.com/sc/scopinions.aspx) - **DONE**
* [Tennessee](http://www.tsc.state.tn.us/courts/supreme-court/opinions) - **DONE**
* [Tennessee Criminal Appellate Court](http://www.tsc.state.tn.us/courts/court-criminal-appeals/opinions) - **DONE**
* [Tennessee Court of Appeals](http://www.tsc.state.tn.us/courts/court-appeals/opinions) - **DONE**
* [Texas](http://www.search.txcourts.gov/Docket.aspx?coa=cossup&FullDate=5/24/2013) - **DONE**
* Texas Appellate Divisions - **DONE**
* [Utah](http://www.utcourts.gov/opinions/supopin/index.htm) - **DONE**
* [Vermont](http://info.libraries.vermont.gov/supct/op.html) - **DONE**
* [Virginia](http://www.courts.state.va.us/scndex.htm) - **DONE** 
* [Virginia Court of Appeals](http://www.courts.state.va.us/wpcap.htm) - **DONE**
* [Washington](http://www.courts.wa.gov/opinions/index.cfm?fa=opinions.processSearch) - **DONE**
    * Link requires numerous parameters -- see file for details.
* [Washington Court of Appeals](http://www.courts.wa.gov/opinions/index.cfm?fa=opinions.processSearch) - **DONE**
    * Same URL as Wash, but with different parameters.
* [West Virginia](http://www.courtswv.gov/supreme-court/opinions.html) - **DONE**
* [Wisconsin](http://wicourts.gov/supreme/scopin.jsp?begin_date=01/01/2013&end_date=01/01/2014&SortBy=date) - **DONE**
* [Wyoming](http://www.courts.state.wy.us/Opinions.aspx) - **DONE**

## Status of U.S. Territories Courts
* [American Samoa](http://www.asbar.org/archive/resources.htm)
* [Guam](http://www.guamsupremecourt.com/Opinions/opinions.html) Backscrapers to 1996 possible.
* Northern Marianas Islands
    * [Supreme Court](http://www.cnmilaw.org/judicialbranch/supremecourt.html) Backscrapers to 1989 possible.
    * [Superior Court](http://www.cnmilaw.org/superior_12.htm)
* [Puerto Rico](http://www.ramajudicial.pr/RSS/opiniones.xml) (en espanol)
* [U.S. Virgin Islands](http://www.visupremecourt.org/Opinions/Published_Opinions/2014_Published_Opinions/) Backscrapers to 2007 possible. Unpublished opinions also available.
     * [U.S. Virgin Islands Superior Court](http://www.visuperiorcourt.org/opinions/opinions.aspx)

# By Technique #

* Regular Expressions
    * [California](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/state/cal.py?at=default)
    * [Massachusetts](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/state/mass.py?at=default)
    * [Rhode Island (precedential)](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/state/ri_p.py?at=default)
    * [Idaho Ct. Appeal (Civil) (backscraper)](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states_backscrapers/state/idahoctapp_civil.py?at=default)
    * [South Dakota (backscraper)](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states_backscrapers/state/sd.py?at=default)
    * [North Dakota (backscraper)](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states_backscrapers/state/nd.py?at=default)
    * [1st Circuit](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/federal_appellate/ca1.py?at=default)
    * [8th Circuit](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/federal_appellate/ca8.py?at=default)
    * [U.S. Court of Federal Claims](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/federal_special/uscfc.py?at=default)
    * [U.S. Court of Federal Claims (Vaccine) (unpublished)](https://bitbucket.org/mlissner/juriscraper/src/d799fa9c013ebb1801c0999bf88c30828c0ed75f/opinions/united_states/federal_special/uscfc_vaccine_u.py?at=default)
