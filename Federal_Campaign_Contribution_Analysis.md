# Analysis of Questionable And / Or Criminal Federal Political Campaign Contribution Money Payments

[**This**](https://x.com/SilentAudit/status/1993408674317152451) X post shows that Barb(a)ra Streisand paid federal campaign contribution money - many times - with fake L.A. County mailing addresses. Those payments directly violate [**18 U.S.C. § 1519**](https://www.law.cornell.edu/uscode/text/18/1519) and [**18 U.S.C. § 1001**](https://www.justice.gov/archives/jm/criminal-resource-manual-902-1996-amendments-18-usc-1001), because of their fake mailing addresses. They very likely violate tons of additional government laws. Review those criminal Barb(a)ra Streisand payments in these

- [**September 9, 2006**](https://docquery.fec.gov/cgi-bin/fecimg/?26940431288)

- [**January 13, 2020**](https://docquery.fec.gov/cgi-bin/fecimg/?202007159245050026)

- [**May 28, 2020**](https://docquery.fec.gov/cgi-bin/fecimg/?202007159245006240)

dated links. A second September 9, 2006 Streisand [**payment**](https://docquery.fec.gov/cgi-bin/fecimg/?26940922555) somehow mysteriously relates to that known criminal September 9, 2006 Streisand [**payment**](https://docquery.fec.gov/cgi-bin/fecimg/?26940431288), in a so-far unknown way. Federal law enforcement agencies clearly ignored the Streisand crimes. These [**discoveries**](https://www.americanthinker.com/blog/2021/07/the_strange_case_of_barbra_streisands_political_contributions.html) happened awhile back, and they implied that other Federal Election Commission records would also prove criminal behavior. Retail cloud technology innovations made that investigation possible.

The FEC stores federal political campaign contribution money (PCCM) payment information in “Schedule A” data resources. FEC supplies bulk downloads of this data, but the information is difficult to handle. The **fec_fitem_sch_a.dump** resource at [**this**](https://cg-519a459a-0ea3-42c2-b7bc-fa1143481f74.s3-us-gov-west-1.amazonaws.com/bulk-downloads/index.html?prefix=bulk-downloads/data-dump/schedules/) FEC page technically has the Schedule A information for investigation. However, this resource essentially becomes impossible to use, because it has a compressed 92.29 GB filesize - and counting - and it covers hundreds of millions of payment records. A Barb(a)ra Streisand federal political campaign contribution crime happened on September 9, 2006, and one happened on January 13, 2020. The complete Schedule A data for those individual days is a small subset of a data mass that goes back decades. To completely investigate the federal PCCM payments from those specific days, I needed another approach.

I had a Microsoft technical writer role until a recent Microsoft mass layoff. To build cloud software literacies as part of my job search, I started taking [**Amazon Web Services (AWS)**](https://aws.amazon.com/console) classes at [**El Camino College**](https://www.elcamino.edu/academics/areas-of-study/cloud-computing.php). I quickly realized that I could use AWS to research Federal Election Commission (FEC) database resources, to find other FEC payments with questionable and / or criminal mailing addresses. I first built a Python script available [**here**](https://github.com/fbsolo/FEC_analysis/blob/main/fec_scraper_csv.py) to query the FEC web resource. Then, I ran that script in an AWS resource with AWS S3 and EC2 services. With the script, I downloaded the complete 

- **September 9, 2006**

and

- **January 13, 2020**

FEC Schedule A payment records, and I went to work. First, I’ll describe the actual usefulness of those downloaded FEC resources. That focus might get into the weeds, but it has important context. Then, I’ll cover the questionable and / or criminal evidence in those resources, including the Barb(a)ra Streisand crime evidence.

Both download files have this

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'committee_id'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_id'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_name'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_street_1'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_street_2'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_city'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_state'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_zip'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_employer'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_occupation'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contributor_aggregate_ytd'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contribution_receipt_date'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contribution_receipt_amount'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'pdf_url'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'sub_id'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'orig_sub_id'**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**'contribution_receipt_date'**

column structure. That structure has **'contribution_receipt_date'** twice - my mistake. Theoretically, the **'contributor_id'** column data serves as unique identification data for everyone who ever paid PCCM. If the values are unique, it would become straightforward to trace PCCM activity over time, for everyone who paid PCCM. The FEC reported

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**5853** payment records

with

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**September 9, 2006**

dates. Of those, only

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**131 records** (2.23%)

even have contributor ID values. Of those values, only

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**80 values**

are unique. FEC reported

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**299174** payment records

with

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**January 13, 2020**

dates. Of those, only

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**77443 records** (26%)

have contributor_id values. Of those values, only

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**610 values**

are unique. The following tables summarize the problems.

<img width="629" height="243" alt="img_1" src="https://github.com/user-attachments/assets/ab8c507c-8ff4-48e3-af13-2ab2b1cfd50c" />

Those numbers need to look like this:

<img width="628" height="245" alt="img_2" src="https://github.com/user-attachments/assets/55b371bd-0952-45df-b8da-7ea4216eb86e" />

The tables show that FEC data is definitely junk for those two days, and very likely for ALL days. The FEC needs to force everyone who pays PCCM to an American political campaign, in any American jurisdiction, to use a unique contributor ID. The FEC must also update its existing data resources to include this information. The FEC never did any of this. A contributor ID number needs to work exactly like a social security number. The federal government knows how to do this, because almost every piece of government forces every American to use social security numbers. Even if a contributor makes contributions with different names and / or mailing addresses, that contributor ID number would make it easier to trace contribution behaviors and volumes over time. The existing FEC policy helped hide the known Barb(a)ra Streisand crimes. I’ll cover those crimes later on.
The download table information also has a **'sub_id'** column. In the FEC data resources, the **'sub_id'** column data should uniquely identify each separate political campaign contribution money payment. Scroll down at [**this**](https://www.fec.gov/campaign-finance-data/contributions-individuals-file-description/) page to see that the FEC makes that exact claim. They state that in their data resources, each contribution payment has a unique **sub_id** value. Nope. Each of the 5853 September 9, 2006 payments has a **sub_id** value, so that’s good. However, only 266 of those values are unique. Each of the 299147 January 13, 2020 payments has a **sub_id** value, so that’s also good. However, only 1885 of those values are unique. The following tables show the problems.

<img width="628" height="210" alt="img_3" src="https://github.com/user-attachments/assets/9659731c-1fa7-4d57-b386-ea8191d716aa" />

Those numbers need to look like this:

<img width="631" height="214" alt="img_4" src="https://github.com/user-attachments/assets/b92e8d3b-2ac9-4d53-b1a8-579da5b45838" />

Once again, total junk. Because of these problems, the existing **sub_id** information is 100% useless. Every FEC payment record needs a unique **sub_id** value. Those values, combined with unique, genuine, reliable contributor_id values, would make it straightforward to trace the payment volumes and behaviors of everyone who pays **PCCM**. Basic database mechanics would make this possible. Although each FEC payment record has a **pdf_url** value, those values point to payment image webpages. Each of those images has three payments. As a result, the pdf_url values are not unique and they won’t help Americans analyze FEC data. 

We’ll now focus on federal political campaign contribution crimes. As I explained above, I downloaded the complete September 9, 2006 and January 13, 2020 FEC Schedule A payment records. To find payments with fake, criminal mailing addresses, I first built a spreadsheet with all of the September 9, 2006 FEC payment information, combined with seven rows from the January 13, 2020 payment information. One of the January 13, 2020 payment information rows includes the known criminal Streisand [**payment**](https://docquery.fec.gov/cgi-bin/fecimg/?202007159245050026) that happened on that date. The list had these

```text
row_id_for_XL_sheet    street    secondary    city    state    zipcode
```

columns. The **row_id_for_XL_sheet** column values matched the mailing address scan results with data resources generated in later operations. Many different web vendors offer mailing address validation products, and after some research, I picked [**Smarty**](https://www.smarty.com/) as the best overall option for quality, data volume, and price. Because of Smarty mechanics, I had to independently switch the **secondary** and **street** column values for the September 9, 2006 Barb(a)ra Streisand payments. After the Smarty list upload, Smarty built a result set that flagged fake addresses. Next, I manually checked each flagged fake address row with both [**Google Maps**](https://www.google.com/maps) and the U.S. Postal Service mailing address [**validator**](https://tools.usps.com/zip-code-lookup.htm?byaddress). Those manual checks threw out more than one address as valid. Finally, I combined the relevant rows from the FEC download files with the Smarty result set, to build two Excel spreadsheets, the first one available [**here**](https://github.com/fbsolo/FEC_analysis/blob/main/20060909_FEC_Schedule_A_records.xlsx) and the second one available in two parts [**here**](https://github.com/fbsolo/FEC_analysis/blob/main/20200113_FEC_Schedule_A_records_Part_1.xlsx) and [**here**](https://github.com/fbsolo/FEC_analysis/blob/main/20200113_FEC_Schedule_A_records_Part_2.xlsx). In those three Excel 2007 files, the actual mailing address information is redacted. The [**summary Excel file**](https://github.com/fbsolo/FEC_analysis/blob/main/result_set_received_from_Smarty%20(verified%20bad%20rows%20and%20one%20good%20row).xlsx) shows 43 federal political campaign contributions with questionable and / or criminal mailing addresses, and one payment with a valid mailing address. Barb<big><big><big><strong><em>A</em></strong></big></big></big>ra Streisand personally made two of those criminal payments. Even worse, these September 9, 2006 images

- [**payment 1**](https://docquery.fec.gov/cgi-bin/fecimg/?27930854735)

- [**payment 2**](https://docquery.fec.gov/cgi-bin/fecimg/?27930854741)

- [**payment 3**](https://docquery.fec.gov/cgi-bin/fecimg/?27930854757)

show payments with zero mailing address information. Why did the people who made these payments use at best questionable addresses? Why did the FEC ignore those payments? Because of the proven at best questionable mailing addresses, and missing addresses, in this small payment sample, the FEC must scan every Schedule A [**payment record**](https://cg-519a459a-0ea3-42c2-b7bc-fa1143481f74.s3-us-gov-west-1.amazonaws.com/bulk-downloads/index.html?prefix=bulk-downloads/data-dump/schedules/) it has - 92.29 GB so far - to catch the fake addresses. If they don’t feel like it, maybe a crowd-source operation could handle it.

We The People employ Federal Election [**Commissioners**](https://www.fec.gov/about/leadership-and-structure/) to catch questionable PCCM payments. Those commissioners had and have means, motive, opportunity, and responsibility to catch and prosecute all criminal PCCM payments. They obviously had the evidence available to them all along and for whatever reason, they did not do their jobs. Each criminal payment is a crime scene and a conspiracy, because money moved between two stakeholders through American financial systems. I’m not a lawyer, but since each of these payments is a conspiracy, and if conspiracies cancel statute of limitation laws, then everyone involved in each of those payments - on all ends - can apparently still perp-walk. Focus on the [**September 9, 2006**](https://docquery.fec.gov/cgi-bin/fecimg/?26940431288) criminal Streisand payment. The payment involves at least four stakeholders

1.	Barbara Streisand
2.	Boulevard Management
3.	The CT representative Joseph Courtney **Courtney for Congress** [**committee**](https://www.fec.gov/data/committee/C00410233/)
4.	CT representative [**Joseph Courtney**](https://courtney.house.gov/)

each involved in criminal behavior. An FEC website dashboard that would build a clean, one-click list of Barb(a)ra Streisand(s) PCCM payments would make it easier to catch PCCM crimes. The FEC won’t build it, so I built a [**prototype**](https://docs.google.com/spreadsheets/d/1ymexbgHiN72AK0LX73KZxcFgGPDrohT45TXYRQ0KIDg/edit?gid=403003048#gid=403003048&range=A33:F33) for them. Without that spreadsheet product, I would never have found the known Barb(a)ra Streisand PCCM crimes. That magic prototype actually works better than the FEC search engine, because it shows a November 2, 2018 Barbra Streisand [**PCCM payment**](https://docquery.fec.gov/cgi-bin/fecimg/?201812069135105932) to the (Eric) [**Swallwell for Congress committee**](https://www.fec.gov/data/committee/C00502294/). For some unknown mysterious reason, [**this**](https://www.fec.gov/data/receipts/individual-contributions/?contributor_name=Streisand&min_date=11%2F01%2F2018&max_date=11%2F03%2F2018) FEC search engine link shows that FEC decided to hide that payment. If the link doesn’t work, first zero out all filter values at the FEC search [**engine**](https://www.fec.gov/data/receipts/individual-contributions/), and then use these

- **CONTRIBUTOR DETAILS**

	- **Name**:			Streisand

- **RECEIPT DATE RANGE**

    - **Beginning**:	11/01/2018

    - **Ending**:		11/03/2018

filter values.

## Jury Duty

A while back, I started researching jury duty law, in part to see how Barb(a)ra Streisand(s) handles jury duty. Los Angeles County potentially has a proud tradition of [**alleged corruption**](https://www.courthousenews.com/disgraced-la-county-assessor-john-noguez-finally-sees-day-in-court/). I discovered that the Los Angeles County jury duty system definitely has a doxxing corruption ring that started in 1962. It’s still in business because no one ever perp-walked for it. I got the scoop and independently broke the [**story**](https://ijuror.blogspot.com/2020/02/celebrity-paperwork-from-los-angeles.html); see a summary of the evidence [**here**](https://docs.google.com/spreadsheets/d/19wIUcQMSVSCbLQWAmc_Ae-yKV3IH154Gh4MmjlDZeq8/edit?gid=726297944#gid=726297944). All that is bad enough. To make it worse, verified Barb(a)ra Streisand crimes very definitely potentially tie into potential jury duty corruption crimes. If the L.A. County jury duty system believes that Barb(a)ra Streisand(s) reside(s) at one of her / their fake L.A. County mailing addresses, every time it sends her / them jury duty paperwork, that paperwork will bounce because the mailing address does not exist, and she / they will never show up for jury duty, because she / they never got the paperwork. At this time, no available evidence proves this happens. That said, pieces of government across all jurisdictions, layers, and branches share personal information about American citizens without restriction. The FEC potentially shared Barbara Streisand criminal mailing address information with the L.A. County jury duty system. Taken together, all the relevant evidence requires an audit to establish just exactly how Barb(a)ra Streisand(s) handle(s) jury duty. If she / they have involvement in jury duty crimes, then the audit must expand to cover everyone in L.A. County who paid PCCM - starting next with the highest-volume contributor measured by money volume(s), and working down the money volume(s) list. If people who benefit(ted) from jury duty corruption had help from lawyers to make their corruption happen, those lawyers must get instantly and permanently debarred, and their lawyer careers must be destroyed. More generally, everyone involved in proven jury duty corruption, inside and outside of government, needs heavy fines and heavy prison sentences. This includes all lawyers involved in any jury duty corruption of any type.

## Next Steps

It sure looks as if perm day-job government employees have a conflict of interest. PCCM gives them hundreds of millions of incentives to ignore political campaign contribution corruption evidence, and potential jury duty system(s) corruption. American citizens who never paid PCCM - Commoner Americans - can’t compete with the Nobility Americans who pay PCCM. They outbid us. So, Commoner Americans might need to start thinking about jury duty as a PCCM equivalent, as a nonviolent way to compete with Nobility Americans. Government employees and the lawyer industry demand jury duty from us. In exchange for that, Commoner Americans can logically and fairly demand top-to-bottom FEC and jury duty system audits, to find and root out corruption. Strictly non-violent jury duty strikes might motivate OUR government employees, combined with the lawyer industry, to fight against FEC and jury duty system(s) corruption, the same way that the IRS hammers us. It could become as simple as refusals to cast verdict votes in jury duty deliberations. Government employees and the lawyer industry might oppose that idea. Their opposition will have credibility when they show that they fight FEC and jury duty system(s) corruption.
