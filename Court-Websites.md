This page keeps track of the progress of each court and its scrapers for various objects like opinions and oral argument audio files. Opinion scrapers are listed first, oral argument audio file scrapers are next, and then some scraping techniques are listed at the end. 

In theory all courts with completed scrapers should be marked as **DONE**. Once in a while, something is out of sync. You can also see [the courts that have been deployed on CourtListener][1].

This page is a wiki. Please feel free to edit it as you work.

# Opinions
## Federal and Tribal Courts
### Federal Circuit Courts
* **DONE** Opinion scrapers for all Federal Circuit Courts.

## Federal District Courts
* Most Federal District Courts are going to be handled by the WrittenOpinions report provided by PACER. However, some District Courts have an opinions page that may be preferable or contain different material. We'll list those here:
    * **DONE** [District Court of D.C.](https://ecf.dcd.uscourts.gov/cgi-bin/Opinions.pl?2014) (2014 page; set up a year variable in main scraper)
    * **DONE** [District Court of D.C.](https://ecf.dcd.uscourts.gov/cgi-bin/Opinions.pl?) (everything for backscraper)

## Federal Courts of Special Jurisdiction
* [Patent Trial and Appeal Board](http://www.patentboardferret.com/decisions)
* [U.S. GAO](http://www.gao.gov/legal/index.html)
* **DONE** [Merit Systems Protection Board (Precedential)](http://mspb.gov/decisions/precdec.htm) and [Non-precedential](http://mspb.gov/decisions/nonprecdec.htm)
* **DONE** [U.S. Court of Appeals for the Armed Forces](http://www.armfor.uscourts.gov/newcaaf/opinions.htm)
    * [U.S. Army Court of Criminal Appeals](https://www.jagcnet.army.mil/8525749F007224E4)
    * **DONE** [U.S. Navy-Marine Corps Court of Criminal Appeals](http://www.jag.navy.mil/courts/opinion_archive.htm)
    * [U.S. Coast Guard Court of Criminal Appeals](http://www.uscg.mil/Legal/cca/Court_of_Criminal_Appeals_Opinions/Year2013/Year2013.asp)
    * **DONE** [U.S. Air Force Court of Criminal Appeals](http://afcca.law.af.mil/content/opinions.php%3Ftabid=3.html)
* [Judicial Panel On Multidistrict Litigation](http://www.jpml.uscourts.gov/) (will need to use PACER as filing date not available otherwise)
* **DONE-ISH** [U.S. Court of Appeals for Veterans Claims](http://www.uscourts.cavc.gov/) 
    * (except annual [zip files of opinions](http://www.uscourts.cavc.gov/research_court_cases/ArchivePanelJudgeDecisions.cfm) from 1989-1999 without metadata which are also available.)
* **DONE** [U.S. Court of Federal Claims](http://www.uscfc.uscourts.gov/)
* **DONE** [U.S. Court of International Trade](http://www.cit.uscourts.gov/)
* **DONE** [U.S. Tax Court](http://www.ustaxcourt.gov/)

## Federal Bankruptcy Appellate Panels
* **DOABLE, BUT HARD** [1st Cir. BAP](http://www.bap1.uscourts.gov/index.php?p=opnall) The only way to get date of opinion publication is to use their [search interface](http://www.bap1.uscourts.gov/index.php?p=opnsearch) and to ensure you get less than the max of 200 results, enter "96" "97" "98" ... "11" "12"... in the "Case number begins with" field. Unfortunately these searches do not create a stable URL. Just need a scraper that can submit search queries and this can be done.
* **UNAVAILABLE** [8th Cir. BAP](http://www.mow.uscourts.gov/bankruptcy/opinions/bap.html) We already get these opinions from the regular 8th Cir. page, but they are not clearly designated as BAP opinions there. This link to the BAP court seems promising, but the latest case it has is from 2012. It appears we can't do any better with this.
* **DONE** [9th Cir. BAP](http://www3.ce9.uscourts.gov/web/bap.nsf/by%20Date?OpenView) Seems their new opinions are (also?) on [this part of the ca9 site](http://www.ca9.uscourts.gov/bap/). 
* **DONE** [10th Cir. BAP](http://www.bap10.uscourts.gov/decisions.php) (poor metadata; only lists case number, does not provide case name or date; they do have a [plain text file](http://www.bap10.uscourts.gov/opinions/new/files.bbs) that appears to provide this metadata for at least the most recent case, maybe the most recent week, not clear, and by surfing directories one could get a "modified date" that is probably the opinion date, but who knows, and even then you'd still have no case name.)

## Administrative Boards
* [Board of Patent Appeals and Interferences](http://www.uspto.gov/ip/boards/bpai/decisions/prec/index.jsp) (precedential)
* **DONE** [Board of Veterans' Appeals](http://www.index.va.gov/search/va/bva.html)
* **IN PROGRESS** [Board of Immigration Appeals](http://www.justice.gov/eoir/vll/intdec/lib_indecitnet.html)

## Tribal Courts
* [Assiniboine & Sioux](http://indianlaw.mt.gov/fortpeck/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Cherokee Nation](http://www.cherokeecourts.org/SupremeCourt/SupremeCourtCaseInformationandOpinions.aspx) Multiple pages appears to cover decades of Judicial Appeals Tribunal and Supreme Court Opinions 
* [Confederated Salish & Kootenai](http://indianlaw.mt.gov/salishkootenai/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Crow](http://indianlaw.mt.gov/crow/decisions/default.mcpx) Montana Law Library (not sure if updated or historical only)
* [Grand Ronde](http://www.grandronde.org/archives/) (Javascript-based file folder system)
* [Ho-Chunk Nation](http://www.ho-chunknation.com/?PageId=28) (image-based pdfs)
    * [Ho-Chunk Nation Supreme Court](http://www.ho-chunknation.com/?PageId=108)
    * [Ho-Chunk Nation Trial Court](http://www.ho-chunknation.com/?PageId=115)
        * [Ho-Chunk Nation Trial Court Redistricting and Reapportionment Cases](http://ho-chunknation.com/?PageId=211)
* [Oneida Reporter](http://www.oneidanation.org/government/page.aspx?id=5096) (1992-2008) [Oneida Trial and Appellate Opinions](http://www.oneidanation.org/government/page.aspx?id=4808) (2009-2010)
* [Tribal Court Clearinghouse](http://www.picosearch.com/cgi-bin/ts.pl?keyword=&go.x=0&go.y=0&index=130686&calln=2&query=court&opt=ANY) (2700+ opinions can be found searching for 'court')
* more...

## Military Courts
* [U.S. Army Court of Criminal Appeals](https://www.jagcnet.army.mil/ACCAOpinions#) (Opinions, Memorandum Opinions, and Summary Dispositions)
* **DONE** [Navy-Marine Corps Court of Criminal Appeals](http://www.jag.navy.mil/courts/opinion_archive.htm)
* **DONE** [U.S. Air Force Court of Criminal Appeals](http://afcca.law.af.mil/content/opinions.php%3Ftabid=3.html)
* [Coast Guard Court of Criminal Appeals](http://www.uscg.mil/legal/cca/Court_of_Criminal_Appeals_Opinions/Court_of_Criminal_Appeals_Opinions.asp)
* **DONE** [Armed Services Board of Contract Appeals](http://www.asbca.mil/Decisions/decisions2014.html)

# State and Territorial Courts #
## State Appellate Courts ##
* [List of links](http://www.appellatecourtclerks.org/links.html)
* [Another good list of links](http://www.ncsc.org/Information-and-Resources/Browse-by-State/State-Court-Websites.aspx)

## Status of State Courts ##
* **DONE** Alabama 
* **DONE** [Alaska](http://www.courtrecords.alaska.gov/webdocs/opinions/sp.htm)
    * xpath examples of child, descendant, following-sibling
    * Multiple opinions listed under a single date
    * Assumes precedential
* **DONE** [Arizona](http://www.azcourts.gov/opinions/SearchOpinions.aspx?year=2013&court=999)
    * Titlecase used on case_names field
    * xpath examples of `'contains @id'`
    * Arizona Court of Appeals
         * **DONE** [Division 1](http://www.azcourts.gov/opinions/SearchOpinionsMemoDecs.aspx?court=998)
         * [Division 2](https://www.appeals2.az.gov/ODSPlus/recentDecisions2.cfm) - TODO (Brian and Deb worked on this but ultimately could not figure it out. Would get fewer old opinions, but a more reasonable page by using [their RSS feed](http://www.appeals2.az.gov/AZAppealsFeed.xml).)
    * **DONE** [Arizona Tax Court](http://www.superiorcourt.maricopa.gov/SuperiorCourt/TaxCourt/decisions.asp) TODO
* **DONE** [Arkansas](http://opinions.aoc.arkansas.gov/WebLink8/Browse.aspx?startid=40626) - 
    * Titlecase used on judges field
    * xpath examples all use `@class=`
    * HTML Element converted to string
    * Assumes precedential
    * Court of Appeals merely points to different URL
* **DONE** [Arkansas Court of Appeals](http://opinions.aoc.arkansas.gov/weblink8/Browse.aspx?startid=39308)
    * Extends ark.py
* **DONE** [California](http://www.courtinfo.ca.gov/cgi-bin/opinions-blank.cgi?Courts=S)
    * RegEx used for case_names
    * Replaces abbreviation of 'People' in case_names
    * Handles multiple date formats
    * Assumes precedential
    * Courts of Appeal scrapers just add 'division' metadata
    * Separate page for non-precedential opinions assumes non-precedential
* **DONE** [California Court of Appeals w/various divisions](http://www.courtinfo.ca.gov/cgi-bin/opinions-blank.cgi?Courts=A)
* **DONE** Colorado
    * Court-provided pdf announcement difficult to work with
    * Contact in mid-2013 yielded no change
    * Need to use [state bar page](http://www.cobar.org/opinions/index.cfm?courtid=2)
    * State Bar page for [Court of Appeals](http://www.cobar.org/opinions/index.cfm?courtid=1) **TODO but HARD** (Check with Mike if you want to work on this one.)
* **DONE** [Connecticut](http://jud.state.ct.us/external/supapp/aro.htm#Supreme)
    * Daily page + annual archive TODO
    * Archive pages list multiple opinions under one date; see Alaska for example scraper.
* **DONE** [Delaware Supreme Court](http://courts.delaware.gov/opinions/list.aspx?ag=supreme%20court)
    * **DONE** Delaware Lower Courts
* **DONE** [District of Columbia](http://www.dccourts.gov/internet/opinionlocator.jsf)
* **DONE** [Florida](http://www.floridasupremecourt.org/decisions/opinions.shtml)
    * Lists multiple opinions under each date (see alaska)
    * Many opinions are accompanied by revised opinions or separate orders that are not hyperlinked with their case name. Somewhat similar to padding strategy in /federal/district/dcd could be used.
* **DONE** [Georgia](http://www.gasupreme.us/sc-op/index14.php)  - 
    * Appears to be hand-written HTML with numerous mistakes that make accurate parsing a challenge.
* [Georgia Appeals Court](http://www.gaappeals.us/docketdate/)
    * May require a POST, otherwise looks easy.
* **DONE** [Hawaii](http://www.courts.state.hi.us/opinions_and_orders/opinions/2013/)
* **DONE** [Hawaii Appellate](http://www.courts.state.hi.us/opinions_and_orders/opinions/%s/index.html)
* **DONE** Idaho
    * **DONE** [Idaho Civil](http://www.isc.idaho.gov/appeals-court/sccivil)
    * **DONE** [Idaho Criminal](http://www.isc.idaho.gov/appeals-court/sccriminal)
    * **DONE** [Idaho Court Appeals Civil](http://www.isc.idaho.gov/appeals-court/coacivil)
    * **DONE** [Idaho Court Appeals Criminal](http://www.isc.idaho.gov/appeals-court/coacriminal) - 
    * **DONE** [Idaho Unpublished](http://www.isc.idaho.gov/appeals-court/coaunpublished)
* **DONE** [Illinois Supreme](http://www.state.il.us/court/Opinions/recent_supreme.asp)
* **DONE** [Illinois Appeals](http://www.state.il.us/court/Opinions/recent_appellate.asp)
* **DONE** Indiana:
    * **DONE** [Indiana Supreme](http://www.in.gov/judiciary/opinions/archsup.html)
    * **DONE** Indiana Court of Appeals
    * **DONE** Indiana Tax Court
* **DONE** [Iowa Supreme](http://www.iowacourts.gov/About_the_Courts/Supreme_Court/Supreme_Court_Opinions/index.asp)
    * Releases opinions on Fridays and makes a separate page for each release date.
* **DONE** [Iowa Appeals](http://www.iowacourts.gov/About_the_Courts/Court_of_Appeals/Court_of_Appeals_Opinions/index.asp)
* **DONE** [Kansas Supreme and Appellate](http://www.kscourts.org/Cases-and-Opinions/opinions/default.asp)
* **DONE** [Kentucky Supreme](http://apps.courts.ky.gov/supreme/sc_opinions.shtm)
    * This uses the venerable dtsearch on the backend, which will return everything if you search for 'xfirstword'. Unfortunately, the name of the case is not included in this, making it nearly useless. Good news! You can get the case name from a separate system! 
    * Kentucky App. Ct. **TODO**
* **DONE** [Louisiana](http://search.lasc.org/advanced_search.htm)
    * Only provides results by search query, but a complete result set can be found with the following query: "court OR louisiana OR facts OR page OR district OR circuit OR state OR see". Those are among the top non-stopwords in CourtListener
* **DONE** [Maine](http://www.courts.maine.gov/opinions_orders/supreme/publishedopinions.shtml)
    * Backscrapers to 1997 possible, but errors in handwritten HTML requires attention
* **DONE** [Maryland](http://www.mdcourts.gov/cgi-bin/indexlist.pl?court=both&year=2014&order=bydate&submit=Submit)
* **DONE** [Maryland Court of Special Appeals](http://www.mdcourts.gov/cgi-bin/indexlist.pl?court=cosa&year=2014&order=bydate&submit=Submit)
* **DONE** [Massachusetts](http://www.massreports.com/slipops/redirect.aspx?location=sjcopinions)
    * [massworkcompcom](http://www.mass.gov/lwd/workers-compensation/wc-pubs/rb-decisions/) Need a scraper for these Workers' Comp cases. They call it the Dept. of Industrial Accidents.
* **DONE** [Michigan](http://courts.mi.gov/opinions_orders/opinions_orders/Pages/default.aspx?SearchType=4&Status_Advanced=sct&FirstDate_Advanced=7%2f1%2f1996&LastDate_Advanced=3%2f1%2f2013)
    * **DONE** [Mich. App. Ct.](http://courts.mi.gov/opinions_orders/opinions_orders/pages/default.aspx?SearchType=4&Author_Advanced=&PanelMember_Advanced=&CaseNature_Advanced=0&LowerCourt_Advanced=0&Status_Advanced=coa) 
* **DONE** Minnesota - 
    * Source can be [this](http://mn.gov/lawlib/archive/index.html) or [this](http://www.mncourts.gov/?page=230) (research needed).
    * [Oral arg videos](http://www.tpt.org/courts/)
* **DONE** [Mississippi](http://courts.ms.gov/scripts/websiteX_cgi.exe/GetOpinion?Year=2014&Court=Supreme+Court&Submit=Submit)
    * Completed by Raymond Yee
    * Uses date-based URLs and beginning of year files.
    * **DONE** Mississippi Ct. App.
* **DONE** Missouri - 
    * [Supreme Court](http://www.courts.mo.gov/page.jsp?id=12086&dist=Opinions%20Supreme&date=all&year=2013#all)
    * [Court of Appeals](http://www.courts.mo.gov/page.jsp?id=12086&dist=Opinions&date=all&year=2013#all)
    * Completed by Ben Cassidy
    * Uses date-based URLs
* **DONE** Montana
    * Has extremely long URL. See file for details.
    * Completed by mlr
* **DONE** [Nebraska](http://supremecourt.ne.gov/sc/opinions/$DATE)
* **DONE** [Nebraska Court of Appeals](http://supremecourt.ne.gov/coa/opinions/2013-06-18)
* **DONE** [Nevada](http://www.nevadajudiciary.us/index.php/advance-opinions)
* **DONE** [New Hampshire](http://www.courts.state.nh.us/supreme/opinions/2014/index.htm)
    * Contains a fragment of code, but nothing to get excited about.
* **DONE** [New Jersey Published](http://www.judiciary.state.nj.us/opinions/index.htm)
    * Uses dynamic XPath queries to vary the scrapers for this and the NJ Super Ct scraper
* New Jersey Unpublished
* **DONE** [New Jersey Super Court Appellate Division](http://www.judiciary.state.nj.us/opinions/index.htm)
* **DONE** [New Mexico](http://www.nmcompcomm.us/nmcases/NMSCSlip.aspx)
* **DONE** [New Mexico Court of Appeals](http://www.nmcompcomm.us/nmcases/NMARYear.aspx?db=car&y1=%s&y2=%)
* **DONE** [New York](http://www.courts.state.ny.us/ctapps/decisions.htm)
* **DONE** North Carolina:
    * **DONE** [North Carolina](http://appellate.nccourts.org/opinions/?c=sc&year=2014)
    * **DONE** North Carolina Court of Appeals
    * North Carolina Business Court [ncsuperct](http://www.ncbusinesscourt.net/new/opinions/)
* **DONE** [North Dakota](http://www.ndcourts.gov/opinions/month/May2014.htm)
    * Shows how two example files can be used for extensive testing.
* **DONE** [North Dakota Court of Appeals](http://www.ndcourts.gov/opinions/month/May2014.htm)
* **DONE** [Ohio](http://www.sconet.state.oh.us/ROD/docs/default.asp?Page=1&Sort=docdecided%20DESC&PageSize=25&Source=0&iaFilter=2012&ColumnMask=669)
* **DONE** [Oklahoma](http://court-url.gov/some-path.html)
* **DONE** [Oregon](http://www.publications.ojd.state.or.us/Pages/OpinionsSC.aspx)
    * [Oregon Ct. App.](http://www.publications.ojd.state.or.us/Pages/OpinionsCOA.aspx) **TODO**
* **DONE** [Pennsylvania](http://www.pacourts.us/courts/supreme-court/court-opinions/)
* **DONE** [Rhode Island](http://www.courts.ri.gov/Courts/SupremeCourt/Opinions/Opinions%20%282012-2013%29.aspx)
    * [Rhode Island Superior Court](https://www.courts.ri.gov/Courts/SuperiorCourt/Pages/Decisions.aspx)
* **DONE** [South Carolina](http://www.judicial.state.sc.us/opinions/indexSCPub.cfm?year=2014&month=06)
    * [South Carolina Ct. App.](http://www.judicial.state.sc.us/opinions/indexCOAPub.cfm) **TODO**
* **DONE** [South Dakota](http://www.sdjudicial.com/sc/scopinions.aspx)
* **DONE** [Tennessee](http://www.tsc.state.tn.us/courts/supreme-court/opinions)
* **DONE** [Tennessee Criminal Appellate Court](http://www.tsc.state.tn.us/courts/court-criminal-appeals/opinions)
* **DONE** [Tennessee Court of Appeals](http://www.tsc.state.tn.us/courts/court-appeals/opinions)
* **DONE** [Texas](http://www.search.txcourts.gov/Docket.aspx?coa=cossup&FullDate=5/24/2013)
    * **DONE** Texas Appellate Divisions
* **DONE** [Utah](http://www.utcourts.gov/opinions/supopin/index.htm)
    * [Utah Ct. App.](http://www.utcourts.gov/opinions/appopin/index.htm) **TODO**
* **DONE** [Vermont](http://info.libraries.vermont.gov/supct/op.html)
* **DONE** [Virginia](http://www.courts.state.va.us/scndex.htm)
* **DONE** [Virginia Court of Appeals](http://www.courts.state.va.us/wpcap.htm)
* **DONE** [Washington](http://www.courts.wa.gov/opinions/index.cfm?fa=opinions.processSearch)
    * Link requires numerous parameters -- see file for details.
* **DONE** [Washington Court of Appeals](http://www.courts.wa.gov/opinions/index.cfm?fa=opinions.processSearch)
    * Same URL as Wash, but with different parameters.
* **DONE** [West Virginia](http://www.courtswv.gov/supreme-court/opinions.html)
* **DONE** [Wisconsin](http://wicourts.gov/supreme/scopin.jsp?begin_date=01/01/2013&end_date=01/01/2014&SortBy=date)
    * Wisconsin Ct. App. **TODO**
* **DONE** [Wyoming](http://www.courts.state.wy.us/Opinions.aspx)

## Status of U.S. Territories Courts
* [American Samoa](http://www.asbar.org/archive/resources.htm)
* [Guam](http://www.guamsupremecourt.com/Opinions/opinions.html) Backscrapers to 1996 possible.
* Northern Marianas Islands
    * [Supreme Court](http://www.cnmilaw.org/judicialbranch/supremecourt.html) Backscrapers to 1989 possible.
    * [Superior Court](http://www.cnmilaw.org/superior_12.htm)
* [Puerto Rico](http://www.ramajudicial.pr/RSS/opiniones.xml) (en espanol)
* [U.S. Virgin Islands](http://www.visupremecourt.org/Opinions/Published_Opinions/2014_Published_Opinions/) Backscrapers to 2007 possible. Unpublished opinions also available.
     * [U.S. Virgin Islands Superior Court](http://www.visuperiorcourt.org/opinions/opinions.aspx)

# Oral Argument Audio Files
## Federal and Tribal Courts
### Federal Circuit Courts 
* **DONE** Oral Argument scrapers for all (nine) Federal Circuit Courts that support it:
    * **DONE** [1st Circuit](http://www.ca1.uscourts.gov/files/audio/audiorss.php): RSS files are in form: http://www.ca1.uscourts.gov/files/audio/##-####.mp3
    * **IMPOSSIBLE** 2d Circuit: None that I can find.
    * **DONE, EXCEPT BACKSCRAPER** [3rd Circuit](http://www.ca3.uscourts.gov/oralargument/ListArguments7.aspx): Last 7 days are listed. Files are in form: http://www.ca3.uscourts.gov/oralargument/audio/##-####PlaintiffvDefendant.wma
        * Entire archive listed here: http://www.ca3.uscourts.gov/oralargument/ListArgumentsAll.aspx
    * **DONE** 4th Circuit: [HTML](http://www.ca4.uscourts.gov/OAarchive/OAlist.asp), [RSS](http://pacer.ca4.uscourts.gov/calendar/OralArgumentAudioUpdates.rss)
    * **DONE** [5th Circuit](http://www.ca5.uscourts.gov/OralArgumentRecordings.aspx): files are in form: http://www.ca5.uscourts.gov/OralArgRecordings/09/##-#####_M-D-YYYY.wma
    * **DONE** [6th Circuit](http://www.ca6.uscourts.gov/internet/court_audio/aud1.php)
    * **DONE** [7th Circuit](http://www.ca7.uscourts.gov/fdocs/docs.fwx): Past week. Files are in form: http://www.ca7.uscourts.gov/fdocs/docs.fwx?submit=showbr&shofile=##-####_001.mp3
    * **DONE** [8th Circuit](http://8cc-www.ca8.uscourts.gov/circ8rss.xml): Files are in form: http://8cc-www.ca8.uscourts.gov/OAaudio/2010/2/######.MP3 (case number w/o hyphen)
    * **DONE** [9th Circuit](http://www.ca9.uscourts.gov/media/):  files are linked to in form: http://www.ca9.uscourts.gov/media/view_subpage.php?pk_id=0000005305 (random #?) and then on a subsequent page: http://www.ca9.uscourts.gov/datastore/media/2010/04/09/##-#####.wma 

## States
A good [list of links from NCSC is here](http://www.ncsc.org/Topics/Appellate/Appellate-Procedure/State-Links.aspx?cat=Appellate%20Court%20Oral%20Arguments%20Online).

### Audio available: 
 * Alaska
    * [Supreme Court](http://www.360north.org/alaska-supreme-court/?startPage=1) Select cases. Must click through to each case for audio link. 
 * Colorado
    * [Supreme Court](http://www.courts.state.co.us/Courts/Supreme_Court/Oral_Arguments/Index.cfm) Straightforward
    * [Court of Appeals](http://www.courts.state.co.us/Courts/Court_of_Appeals/Oral_Arguments/Index.cfm) Same format.
 * [Hawaii](http://www.courts.state.hi.us/courts/oral_arguments/recordings_archive) Have to follow link to get to page with audio file link.
 * [Indiana] (https://mycourts.in.gov/arguments/) Supreme, Appeals, and Tax. Video too. Must follow link to individual case page.
 * Illinois
    * [Supreme Court](http://www.state.il.us/court/Media/On_Demand.asp) Audio and Video
    * [Illinois Ct. App.](http://www.state.il.us/court/Media/Appellate/) All 5 Districts + Workers Comp.
 * [Michigan](http://courts.mi.gov/Courts/MichiganSupremeCourt/oral-arguments/Pages/default.aspx) Click-through for each
 * [Missouri](http://www.courts.mo.gov/SUP/index.nsf/Docket?OpenView) Each day has its own "Case summary" link.
 * [Nebraska](https://supremecourt.nebraska.gov/sc/archive/2014-10)
 * [North Dakota](http://www.ndcourts.gov/Calendar/) Typically posted by 5pm on day of argument. Recent cases in sidebar, click through to each case. 
 * [Tennessee](http://www.tncourts.gov/courts/supreme-court/oral-arguments) Supreme, Ct. App., Ct. Crim. App., & Workers Comp. (No direct audio link; uses javascript or something)
 * Texas
    * [Supreme Court](http://www.texasbarcle.com/CLE/TSCSearchResults.asp) Audio and Video
 * Utah
    * [Supreme Court](http://65.100.237.89/courts/sup/streams/) Seems like "Session" files may be redundant. Check.
    * [Court of Appeals](http://65.100.237.89/courts/appell/streams/)
 * Virginia
    * [Supreme Court](http://www.courts.state.va.us/courts/scv/oral_arguments/home.html)
    * [Court of Appeals](http://www.courts.state.va.us/courts/scv/oral_arguments/home.html)
 * Washington
    * Supreme court is video only (see below)
    * [Court of Appeals Division 1](https://www.courts.wa.gov/appellate_trial_courts/appellateDockets/index.cfm?fa=appellateDockets.showDateList&courtId=a01&archive=y) click-through for each date
    * [Court of Appeals Division 2](https://www.courts.wa.gov/appellate_trial_courts/appellateDockets/index.cfm?fa=appellateDockets.showDateList&courtId=a02&archive=y) click through for each date
    * [Court of Appeals Division 3](https://www.courts.wa.gov/appellate_trial_courts/appellateDockets/index.cfm?fa=appellateDockets.showDateList&courtId=a03&archive=y) click through for each date 
 * Wisconsin
    * [Supreme Court](https://www.wicourts.gov/supreme/scoa.jsp?docket_number=&begin_date=&end_date=&party_name=&sortBy=date)
    * [Court of Appeals](https://www.wicourts.gov/opinions/aoralarguments.htm) Only available for Court of Appeals District II. Must provide search criteria. Seem to be very scant. 

### Video: 
 * Alaska
    * [Supreme Court](http://www.360north.org/alaska-supreme-court/?startPage=1) Select cases. Must click through to each case. 
 * Arizona 
    * [Supreme Court](http://www.azcourts.gov/AZ-Supreme-Court/Live-Archived-Video) Video only
 * Arkansas
    * [Supreme Court](http://arkansas-sc.granicus.com/ViewPublisher.php?view_id=2)
 * [Delaware](http://courts.delaware.gov/supreme/oralarguments/) (Video seems preferred in 2014, same through 2016)
 * [Indiana](https://mycourts.in.gov/arguments/) Supreme, Appeals, and Tax. Video too. Must follow link to individual case page.
 * Florida
    * [Supreme Court](http://www.wfsu.org/gavel2gavel/)
    * [Fourth District Court of Appeal](http://www.4dca.org/Archived%20videos.shtml)
    * [Fifth District Court of Appeal](http://www.5dca.org/ArchivedOAs/archivedoralarg.htm) Must click through to a PDF for individual days of arguments, which then contain strange links to video. 
 * [Georgia](http://www.gasupreme.us/court-information/oral-arguments/)
 * [Kansas](http://www.kscourts.org/kansas-courts/supreme-court/archived-arguments.asp) Must click through to each month
 * [Indiana] (https://mycourts.in.gov/arguments/) Supreme, Appeals, and Tax. Video too. Must follow link to individual case page.
 * Illinois
    * [Supreme Court](http://www.state.il.us/court/Media/On_Demand.asp) Audio and Video
    * [Illinois Ct. App.](http://www.state.il.us/court/Media/Appellate/) All 5 Districts + Workers Comp.
 * [Maryland](http://www.courts.state.md.us/coappeals/webcasts/webcastarchive.html) VIDEO ONLY! **DONE**
 * [Nebraska](https://supremecourt.nebraska.gov/sc/archive/2014-10)
 * [New Jersey](http://www.judiciary.state.nj.us/webcast/archive.html)
 * [New York](http://www.nycourts.gov/ctapps/OA-Archives.htm)
 * [Massachusetts](http://www2.suffolk.edu/sjc/) Videos
 * [Michigan](http://www.michbar.org/courts/virtualcourt)
 * [Ohio](http://www.ohiochannel.org/collections/supreme-court-of-ohio;jsessionid=4af49a3756ad81151909ce0c8c3e?0)
 * Texas
    * [Supreme Court](http://www.texasbarcle.com/CLE/TSCSearchResults.asp) 
 * [Washington Supreme Court](http://www.tvw.org/archives) requires search for Supreme Court 

# By Technique #

* Regular Expressions
    * [California](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/state/cal.py)
    * [Massachusetts](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/state/mass.py)
    * [Rhode Island (precedential)](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/state/ri_p.py)
    * [Idaho Ct. Appeal (Civil) (backscraper)](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states_backscrapers/state/idahoctapp_civil.py)
    * [South Dakota (backscraper)](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states_backscrapers/state/sd.py)
    * [North Dakota (backscraper)](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states_backscrapers/state/nd.py)
    * [1st Circuit](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/federal_appellate/ca1.py)
    * [8th Circuit](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/federal_appellate/ca8.py)
    * [U.S. Court of Federal Claims](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/federal_special/uscfc.py)
    * [U.S. Court of Federal Claims (Vaccine) (unpublished)](https://github.com/freelawproject/juriscraper/blob/master/opinions/united_states/federal_special/uscfc_vaccine_u.py)


[1]: https://www.courtlistener.com/coverage/#scraped-jurisdictions