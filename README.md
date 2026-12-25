# Sales calling hours by US state

When may a business phone someone to sell something? The national limit is 8 AM to 9 PM, by the clock of the person called ([47 CFR 64.1200(c)(1)](https://www.ecfr.gov/current/title-47/section-64.1200#p-64.1200(c)(1)) and [16 CFR 310.4(c)](https://www.ecfr.gov/current/title-16/section-310.4#p-310.4(c))). 21 states are stricter. Here are all 50 states and Washington, D.C., each with a link to its law.

**[See the map, live, for any state or area code](https://cantelle.app/calling-hours-by-state?utm_source=github&utm_medium=referral)**

## Files

- [`calling-hours.csv`](calling-hours.csv): one row per state, for a spreadsheet.
- [`calling-hours.json`](calling-hours.json): the same for code. Hours are numbers in local time (`[8, 20]` is 8 AM to 8 PM, `null` is no calls that day), in the order Monday to Friday, Saturday, Sunday.

## The 21 stricter states

| State | Monday to Friday | Saturday | Sunday | Legal holidays | Most calls in 24 hours | Your own customers | Law |
|---|---|---|---|---|---|---|---|
| Alabama | 8 AM to 8 PM | 8 AM to 8 PM | No calls | No calls |  | Covered too | [Ala. Admin. Code r. 770-X-5-.17](https://admincode.legislature.state.al.us/api/rule/770-X-5-.17) |
| Connecticut | 9 AM to 8 PM | 9 AM to 8 PM | 9 AM to 8 PM | Same |  | Left out if recent | [Conn. Gen. Stat. 42-288a(c)](https://www.cga.ct.gov/current/pub/chap_743m.htm) |
| Florida | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same | 3 | Covered too | [Fla. Stat. 501.616(6)](https://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599/0501/Sections/0501.616.html) |
| Kentucky | 10 AM to 9 PM | 10 AM to 9 PM | 10 AM to 9 PM | Same |  | Left out if recent | [KRS 367.46955(16)](https://apps.legislature.ky.gov/law/statutes/statute.aspx?id=48885) |
| Louisiana | 8 AM to 8 PM | 8 AM to 8 PM | No calls | No calls |  | Covered too | [La. PSC General Order R-35852 (implements La. R.S. 45:844.11 et seq.)](https://lpsc.louisiana.gov/docs/DNC/General-Order-3-10-2021-R-35852.pdf) |
| Maryland | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same | 3 | Covered too | [Md. Code, Com. Law 14-4502(c)](https://mgaleg.maryland.gov/mgawebsite/Laws/StatuteText?article=gcl&section=14-4502&enactments=false) |
| Massachusetts | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same |  | Left out if recent | [M.G.L. c. 159C s. 3](https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXXII/Chapter159C/Section3) |
| Michigan | 9 AM to 9 PM | 9 AM to 9 PM | 9 AM to 9 PM | Same |  | The law does not say | [MCL 750.540e(1)(f)](https://legislature.mi.gov/Laws/MCL?objectName=mcl-750-540e) |
| Minnesota | 9 AM to 9 PM | 9 AM to 9 PM | 9 AM to 9 PM | Same |  | Left out if recent | [Minn. Stat. 325E.30](https://www.revisor.mn.gov/statutes/cite/325E.30) |
| Mississippi | 8 AM to 8 PM | 8 AM to 8 PM | No calls | Same |  | Covered too | [Miss. Code 77-3-723(1) (as amended by HB 1350, 2024)](https://billstatus.ls.state.ms.us/documents/2024/html/HB/1300-1399/HB1350SG.htm) |
| Nevada | 9 AM to 8 PM | 9 AM to 8 PM | 9 AM to 8 PM | Same |  | Covered too | [NRS 598.0918(3)](https://www.leg.state.nv.us/NRS/NRS-598.html) |
| New Mexico | 9 AM to 9 PM | 9 AM to 9 PM | 9 AM to 9 PM | Same |  | Left out if recent | [NMSA 57-12-22(B)(5)](https://www.nmlegis.gov/Sessions/03%20Regular/FinalVersions/senate/SB0573FSS.html) |
| Oklahoma | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same | 3 | Left out if recent | [15 O.S. 775C.4(A) (HB 3168 of 2022)](https://oklegislature.gov/cf_pdf/2021-22%20ENR/hB/HB3168%20ENR.PDF) |
| Oregon | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same | 3 | Left out if recent | [ORS 646.563(1)(b)](https://www.oregonlegislature.gov/bills_laws/ors/ors646.html) |
| Pennsylvania | 9 AM to 7 PM | 9 AM to 7 PM | No calls | No calls |  | Left out if recent | [73 P.S. 2245(a)(1) and (10), as amended by Act 47 of 2026](https://www.palegis.us/legislation/bills/text/HTM/2025/0/SB0992/PN1649) |
| Rhode Island | 9 AM to 6 PM | 10 AM to 5 PM | No calls | No calls |  | Left out if recent | [R.I. Gen. Laws 5-61-3.6 and 5-61-2(2)](https://webserver.rilegislature.gov/Statutes/TITLE5/5-61/5-61-2.htm) |
| South Dakota | 9 AM to 9 PM | 9 AM to 9 PM | No calls | Same |  | Left out if recent | [SDCL 37-30A-3(2)](https://sdlegislature.gov/api/Statutes/37-30A-3.html?all=true) |
| Texas | 9 AM to 9 PM | 9 AM to 9 PM | Noon to 9 PM | Same |  | Left out if recent | [Tex. Bus. & Com. Code 301.051(b)(2)](https://tcss.legis.texas.gov/resources/BC/htm/BC.301.htm) |
| Utah | 8 AM to 9 PM | 8 AM to 9 PM | No calls | No calls |  | Covered too | [Utah Code 13-25a-103(3)](https://le.utah.gov/xcode/Title13/Chapter25A/C13-25a-S103_2022050420220504.pdf) |
| Washington | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same |  | Covered, except about something they bought in the last 12 months | [RCW 80.36.390(8); RCW 19.158.040(2)](https://app.leg.wa.gov/RCW/default.aspx?cite=80.36.390) |
| Wyoming | 8 AM to 8 PM | 8 AM to 8 PM | 8 AM to 8 PM | Same |  | Left out if recent | [Wyo. Stat. 40-12-302(d)](https://wyoleg.gov/statutes/compress/title40.pdf) |

The other states follow the national hours: we found no stricter rule there.

## Before you use it

- The hours are for calls that sell something, where the person called lives. An area code gives the state of the number, which can differ from where its owner lives now.
- "Left out if recent" means that the state's hours do not cover people who bought from you recently. Some laws say how recent, others do not.
- Connecticut: Unless the person is your customer or asked for the call, they must agree in writing before any sales call.
- Louisiana: Its hours also cover calls about a bill, and check-up reminders from dentists, optometrists, chiropractors and vets. During a state of emergency, all sales calls stop, even to your customers. The Public Service Commission then allows them again, only to your customers and people who asked for the call.
- Michigan: These hours come from a law on calls made to harass people. Keep them for every sales call, to be safe.
- Nevada: West Wendover is on Mountain Time, one hour ahead of the rest of the state.
- A state may have other rules: a license, a do-not-call list, consent for a recorded or AI voice. They are not here.
- Laws last read on December 24, 2026. This is general information, not legal advice: read the law before you rely on it.

## Found a mistake?

Open an issue with a link to the law. We correct the map and these files together.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse it as you like, with a link to https://cantelle.app/calling-hours-by-state. Made by [Cantelle](https://cantelle.app/?utm_source=github&utm_medium=referral).
