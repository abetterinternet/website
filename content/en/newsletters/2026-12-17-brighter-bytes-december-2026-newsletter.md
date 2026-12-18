---
title: "Brighter Bytes - December 2026 Newsletter"
date: "2026-12-17T10:13:23-08:00"
excerpt: "Let's Encrypt • “Everyone is taking this incredibly seriously”: Preparing for the Post-Quantum Web • Cryptographic Algorithm Plans and Recommendations • Moving Certbot Users to Stronger Certificates • Prossimo • ntpd-rs Has a New Name: Statime • Shout-Outs • Josh Aas talks AI and encryption with ABC News • Looking Back on 2026 • Our 2026 Annual Report Is Here • If ISRG's 2026 Had Release Notes… • Happy New Year!"
type: "newsletter"
---

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta content="text/html; charset=utf-8" http-equiv="Content-Type" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <!-- Facebook sharing information tags -->
    <meta property="og:title" content="{{Subject}}" />

    <title>{{Subject}}</title>
</head>

<body bgcolor="#FAFAFA" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; height: 100% !important; width: 100% !important; background-color: #f9f7ed; margin: 0; padding: 0;">
<style type="text/css">#outlook a {
              padding: 0;
          }
          .body{
              width: 100% !important;
              -webkit-text-size-adjust: 100%;
              -ms-text-size-adjust: 100%;
              margin: 0;
              padding: 0;
          }
          .ExternalClass {
              width:100%;
          }
          .ExternalClass,
          .ExternalClass p,
          .ExternalClass span,
          .ExternalClass font,
          .ExternalClass td,
          .ExternalClass div {
              line-height: 100%;
          }
          img {
              outline: none;
              text-decoration: none;
              -ms-interpolation-mode: bicubic;
          }
          a img {
              border: none;
          }
          p {
              margin: 1em 0;
          }
          table td {
              border-collapse: collapse;
          }
          /* hide unsubscribe from forwards*/
          blockquote .original-only, .WordSection1 .original-only {
            display: none !important;
          }

          @media only screen and (max-width: 480px){
            body, table, td, p, a, li, blockquote{-webkit-text-size-adjust:none !important;} /* Prevent Webkit platforms from changing default text sizes */
            body{width:100% !important; min-width:100% !important;} /* Prevent iOS Mail from adding padding to the body */

            #bodyCell{padding:10px !important;}

            #templateContainer{
              max-width:600px !important;
              width:100% !important;
            }

            h1{
              font-size:24px !important;
              line-height:100% !important;
            }

            h2{
              font-size:20px !important;
              line-height:100% !important;
            }

            h3{
              font-size:18px !important;
              line-height:100% !important;
            }

            h4{
              font-size:16px !important;
              line-height:100% !important;
            }


            #templatePreheader{display:none !important;} /* Hide the template preheader to save space */

            #headerImage{
              height:auto !important;
              max-width:600px !important;
              width:100% !important;
            }

            .headerContent{
              font-size:20px !important;
              line-height:125% !important;
            }

            #bodyImage{
              height:auto !important;
              max-width:560px !important;
              width:100% !important;
            }

            .bodyContent{
              font-size:18px !important;
              line-height:125% !important;
            }

            .footerContent{
              font-size:14px !important;
              line-height:115% !important;
            }

            .storyImage{float:none !important; display:block !important; width:100% !important; max-width:100% !important; height:auto !important; margin:0 0 15px 0 !important;}

            .footerContent a{display:block !important;} /* Place footer social and utility links on their own lines, for easier access */
          }
</style>
<table align="center" border="0" cellpadding="0" cellspacing="0" id="bodyTable" style="-ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; background-color: #f9f7ed; border-collapse: collapse !important; height: 100% !important; margin: 0; mso-table-lspace: 0pt; mso-table-rspace: 0pt; padding: 0; width: 100% !important" width="100%">
	<tbody>
		<tr>
			<td align="center" id="bodyCell" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt; height: 100% !important; width: 100% !important; border-top-width: 0px; border-top-color: #f9f7ed; border-top-style: solid; margin: 0; padding: 20px;" valign="top"><!-- BEGIN TEMPLATE // -->
			<table border="0" cellpadding="0" cellspacing="0" id="templateContainer" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt; border-collapse: collapse !important; width: 600px; border: 1px solid #f9f7ed;">
				<tbody>
					<tr>
						<td align="center" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt;" valign="top"><!-- BEGIN PREHEADER // -->
						<table border="0" cellpadding="0" cellspacing="0" id="templatePreheader" style="-ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; background-color: #f9f7ed; border-bottom-color: #f9f7ed; border-bottom-style: solid; border-bottom-width: 1px; border-collapse: collapse !important; mso-table-lspace: 0pt; mso-table-rspace: 0pt" width="100%">
							<tbody>
								<tr style="">
									<td align="left" class="preheaderContent" pardot-data="link-color:#3771c8;" pardot-region="preheader_content00" style="text-size-adjust: 100%; color: rgb(128, 128, 128); font-family: Helvetica; font-size: 10px; line-height: 12.5px; text-align: left; padding: 10px 20px; background: rgb(249, 247, 237);" valign="top">The latest news from ISRG: December 2026</td>
									<td align="left" class="preheaderContent" pardot-data="" pardot-region="preheader_content01" style="text-size-adjust: 100%; color: rgb(128, 128, 128); font-family: Helvetica; font-size: 10px; line-height: 12.5px; text-align: left; padding: 10px 20px 10px 0px; background: rgb(249, 247, 237);" valign="top" width="180">&nbsp;</td>
								</tr>
							</tbody>
						</table>
						<!-- // END PREHEADER --></td>
					</tr>
					<tr>
						<td align="center" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt;" valign="top"><!-- BEGIN HEADER // -->
						<table border="0" cellpadding="0" cellspacing="0" id="templateHeader" style="-ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; background-color: #f9f7ed; border-bottom-color: #f9f7ed; border-bottom-style: solid; border-bottom-width: 1px; border-collapse: collapse !important; mso-table-lspace: 0pt; mso-table-rspace: 0pt" width="100%">
							<tbody>
								<tr pardot-repeatable="" style="">
									<td align="left" class="headerContent" pardot-region="header_image" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt; color: #505050; font-family: Helvetica; font-size: 20px; font-weight: bold; line-height: 20px; text-align: left; vertical-align: middle; padding: 0;" valign="top"><img alt="ISRG Brighter Bytes: the latest news from ISRG" border="0" id="headerImage" src="/images/newsletters/2026/2026-12-17-brighter-bytes-december-2026-newsletter/image-01.png" style="width: 620px; border-width: 0px; border-style: solid;" width="620">​​​​​</td>
								</tr>
							</tbody>
						</table>
						<!-- // END HEADER --></td>
					</tr>
					<tr>
						<td align="center" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt;" valign="top"><!-- BEGIN BODY // -->
						<table border="0" cellpadding="0" cellspacing="0" id="templateBody" style="-ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; background-color: #f9f7ed; border-bottom-color: #f9f7ed; border-bottom-style: solid; border-bottom-width: 1px; border-collapse: collapse !important; border-top-color: #f9f7ed; border-top-style: solid; border-top-width: 1px; mso-table-lspace: 0pt; mso-table-rspace: 0pt" width="100%">
							<tbody>
								<tr pardot-repeatable="" style="">
									<td align="left" class="bodyContent" pardot-data="link-color:#3771c8;" pardot-region="body_content00" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; line-height: 21px; text-align: left; padding: 20px; background: rgb(249, 247, 237);" valign="top">
									<h1 style="color: #202020 !important; display: block; font-family: Helvetica; font-size: 26px; font-style: normal; font-weight: bold; letter-spacing: normal; line-height: 26px; margin: 0; padding-bottom:10px; text-align: left"><span style="font-size:28px;"><span style="color:#3771c8;">Let's Encrypt&nbsp;</span></span></h1>

									<h3><span style="font-size:20px;"><span style="color:#003a70;">“Everyone is taking this incredibly seriously”: Preparing for the Post-Quantum Web</span></span></h3>
									<span style="font-size:16px;">Let's Encrypt Senior Software Engineer Samantha Frank sat down with SecureW2 to talk about where the post-quantum transition stands. Protecting key exchange is largely solved, she explained, and modern browsers already use post-quantum key exchange with servers that support it. The harder problem is authentication, and that's where Merkle Tree Certificates come in. It’s the approach Let's Encrypt is implementing to keep post-quantum certificates practical despite much larger signatures. Her advice for sysadmins today: keep browsers, servers and TLS software up to date, and automate certificate renewal with alerts for any certificate that doesn't renew.<br>
									<br>
									Read the full interview <a href="https://outreach.abetterinternet.org/e/1011011/aring-for-the-post-quantum-web/4ymvn/%%email_id%%/h/%%internal.tracker_url_hash%%">here</a>.</span><br>
									&nbsp;
									<h3><span style="font-size:20px;"><span style="color:#003a70;">Cryptographic Algorithm Plans and Recommendations</span></span></h3>
									<span style="font-size:16px;">In response to recent warnings about cryptographic algorithms, Let's Encrypt is accelerating our post-quantum work. We're building support for post-quantum certificates using the ML-DSA algorithm, along with the infrastructure to issue Merkle Tree Certificates (MTCs). We're aiming to make MTCs generally available in February 2027, depending on our own progress and coordination with root programs and browsers.<br>
									<br>
									In the meantime, we recommend that ACME clients default to 384-bit keys when requesting ECDSA certificates and 3072-bit keys when requesting RSA certificates, and that ACME client developers start implementing MTC support. If you use an ACME client, upgrade to the latest version.<br>
									<br>
									Continue reading the full <a href="https://outreach.abetterinternet.org/e/1011011/2026-12-03-crypto-algorithms/4ymvr/%%email_id%%/h/%%internal.tracker_url_hash%%">blog post</a> to learn more.</span><br>
									&nbsp;
									<h3><span style="font-size:20px;"><span style="color:#003a70;">Moving Certbot Users to Stronger Certificates</span></span></h3>
									<span style="font-size:16px;">Certbot is one of the most widely-used ACME clients because it takes a lot of the guesswork out of getting a certificate. Following recent news about concerns related to P-256 curves, the Certbot team released version 5.11.0, which will automatically upgrade most users to the stronger elliptic curve P-384 when their certificates are due for renewal. Make sure you are applying updates to ensure your certificates benefit from this transition.<br>
									<br>
									Read the full post <a href="https://outreach.abetterinternet.org/e/1011011/ow-strengthens-webs-encryption/4ymvv/%%email_id%%/h/%%internal.tracker_url_hash%%">here</a>.</span><br>
									&nbsp;
									<hr></td>
								</tr>
								<tr pardot-repeatable="" style="">
									<td align="left" class="bodyContent" pardot-data="link-color:#3771c8;" pardot-region="body_content00" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; line-height: 21px; text-align: left; padding: 20px; background: rgb(249, 247, 237);" valign="top">
									<h1 style="color: #202020 !important; display: block; font-family: Helvetica; font-size: 26px; font-style: normal; font-weight: bold; letter-spacing: normal; line-height: 26px; margin: 0; padding-bottom:10px; text-align: left"><span style="font-size:28px;"><span style="color:#3771c8;">Prossimo&nbsp;</span></span></h1>

									<h3><span style="font-size:20px;"><span style="color:#003a70;">ntpd-rs Has a New Name: Statime</span></span></h3>
									<span style="font-size:16px;">ntpd-rs, the memory-safe time synchronization software that started in 2022 as part of Prossimo, is getting a new name. Its maintainers at the Trifecta Tech Foundation are renaming it Statime (from the Latin “statim”) as it grows into one utility for both NTP and PTP. The rename comes ahead of the 2.0 release, planned for December 2026. If you run it, binary, systemd unit and crate names are changing (for example, ntpd-rs.service becomes statime.service), so update any scripts or configs that reference them.<br>
									<br>
									Read the full post <a href="https://outreach.abetterinternet.org/e/1011011/-new-name-for-ntpd-rs-statime-/4ymvy/%%email_id%%/h/%%internal.tracker_url_hash%%">here</a>.</span><br>
									&nbsp;
									<hr></td>
								</tr>
								<tr pardot-repeatable="" style="">
									<td align="left" class="bodyContent" pardot-data="link-color:#3771c8;" pardot-region="body_content00" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; line-height: 21px; text-align: left; padding: 20px; background: rgb(249, 247, 237);" valign="top">
									<h1 style="color: #202020 !important; display: block; font-family: Helvetica; font-size: 26px; font-style: normal; font-weight: bold; letter-spacing: normal; line-height: 26px; margin: 0; padding-bottom:10px; text-align: left"><span style="font-size:28px;"><span style="color:#3771c8;">Shout-Outs</span></span></h1>

									<h3><span style="font-size:20px;"><span style="color:#003a70;">Josh Aas talks AI and encryption with ABC News</span></span></h3>
									<span style="font-size:16px;">After reports that AI could weaken common encryption, ABC News asked ISRG co-founder and Executive Director Josh Aas to help put things in perspective. Josh explained that attacks would likely weaken cryptography rather than break it outright, and that the general public doesn't need to panic. His best advice for everyday users: install software updates promptly.<br>
									<br>
									Read the full article <a href="https://outreach.abetterinternet.org/e/1011011/pare-coming-story-id-138708020/4ymwn/%%email_id%%/h/%%internal.tracker_url_hash%%">here</a>.</span><br>
									&nbsp;
									<hr></td>
								</tr>
								<tr pardot-repeatable="" style="">
									<td align="left" class="bodyContent" pardot-data="link-color:#3771c8;" pardot-region="body_content00" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; line-height: 21px; text-align: left; padding: 20px; background: rgb(249, 247, 237);" valign="top"><h1 style="color: #202020 !important; display: block; font-family: Helvetica; font-size: 26px; font-style: normal; font-weight: bold; letter-spacing: normal; line-height: 26px; margin: 0; padding-bottom:10px; text-align: left"><span style="font-size:28px;"><span style="color:#3771c8;">Looking Back on 2026</span></span></h1>

<h3><span style="font-size:20px;"><span style="color:#003a70;">Our 2026 Annual Report Is Here</span></span></h3>
<a href="https://outreach.abetterinternet.org/e/1011011/annual-reports-/4ymwr/%%email_id%%/h/%%internal.tracker_url_hash%%"><img align="right" alt="ISRG 2026 Annual Report" border="0" class="storyImage" height="80" src="/images/newsletters/2026/2026-12-17-brighter-bytes-december-2026-newsletter/image-02.png" style="width: 240px; height: 80px; border-width: 0px; border-style: solid; float: right; margin: 4px 0 10px 15px;" width="240"></a><span style="font-size:16px;">Our 2026 Annual Report is out, covering a big year across Let's Encrypt, Prossimo and Divvi Up: billions of certificates served, progress on post-quantum readiness, and plans to deploy Hickory DNS at Let's Encrypt by the end of 2027. In his note opening the report, Executive Director Josh Aas reflects on a year shaped by AI and a faster post-quantum timeline: “the next year or two is going to be tough, but security and cryptography will end up in a better place.”<br>
<br>
Read the <a href="https://outreach.abetterinternet.org/e/1011011/annual-reports-/4ymwr/%%email_id%%/h/%%internal.tracker_url_hash%%">annual report</a> and Josh's full <a href="https://outreach.abetterinternet.org/e/1011011/2026-12-10-eoy-letter-2026/4ymw8/%%email_id%%/h/%%internal.tracker_url_hash%%">note</a> to learn more.</span><br>
&nbsp;
<h3><span style="font-size:20px;"><span style="color:#003a70;">If ISRG's 2026 Had Release Notes…</span></span></h3>
<span style="font-size:16px;">Here's our changelog:</span>

<table border="0" cellpadding="0" cellspacing="0" style="width: 100%; border-collapse: separate !important; margin: 12px 0 15px 0;" width="100%">
	<tbody>
		<tr>
			<td bgcolor="#103a71" style="background: #103a71; padding: 8px 16px; border-radius: 8px 8px 0 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 12px; line-height: 12px;"><span style="color: #ff5f57;">●</span>&nbsp;<span style="color: #febc2e;">●</span>&nbsp;<span style="color: #28c840;">●</span></td>
		</tr>
		<tr>
			<td bgcolor="#0d1b2a" style="background: #0d1b2a; padding: 16px 18px 6px 18px; border-radius: 0 0 8px 8px;">
			<table border="0" cellpadding="0" cellspacing="0" width="100%">
				<tbody>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Rolled out:</span> Generation Y, our new ISRG Root YE and Root YR, now issuing Let's Encrypt certificates</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Added:</span> six-day and IP address certificates from Let's Encrypt</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">In progress:</span> post-quantum Merkle Tree Certificates at Let's Encrypt, coming soon to a TLS handshake near you</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Hardened:</span> Prossimo's Hickory DNS, after a wave of AI-assisted vulnerability reports</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">In progress:</span> DTLS for Rustls through Prossimo, so web browsers can bring memory safety to more of the connections they make</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Scaled:</span> Divvi Up, past 4.5 billion privacy-preserving reports, with no one's individual data revealed</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Advanced:</span> the VDAF draft behind Divvi Up, now in final review before becoming an RFC</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Shipped:</span> an open source Rust implementation of Longfellow from ISRG Research, a zero-knowledge proof system for privacy-respecting digital identity</td>
					</tr>
					<tr>
						<td style="padding: 0 0 10px 0; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Re-released:</span> the ISRG Root X1 shirt, now in 57 countries on six continents (Antarctica is pending)</td>
					</tr>
					<tr>
						<td style="padding: 12px 0 12px 0; border-top: 1px solid #2c3e55; font-family: Menlo, Consolas, &quot;Courier New&quot;, monospace; font-size: 13px; line-height: 20px; color: #e6edf3;" valign="top"><span style="color: #fe9944; font-weight: bold;">Contributors:</span> our sponsors, our foundation partners, and thousands of individuals and small companies around the world. Thank you for shipping a better Internet with us this year.</td>
					</tr>
				</tbody>
			</table>
			</td>
		</tr>
	</tbody>
</table>
<span style="font-size:16px;">Not in the changelog yet? There's still time to <a href="https://outreach.abetterinternet.org/e/1011011/donate-/4ymwc/%%email_id%%/h/%%internal.tracker_url_hash%%">make a donation</a> before 2027.<br>
<br>
Does your company rely on the work we do? If so, we'd love you to consider <a href="https://outreach.abetterinternet.org/e/1011011/sponsor-/4ymwg/%%email_id%%/h/%%internal.tracker_url_hash%%">becoming a sponsor</a>. See our <a href="https://outreach.abetterinternet.org/e/1011011/gG0UIfhMnZsf--view-usp-sharing/4ymwk/%%email_id%%/h/%%internal.tracker_url_hash%%">sponsorship prospectus</a> for details and reach out to us: <a href="mailto:sponsor@abetterinternet.org">sponsor@abetterinternet.org</a>.&nbsp;&nbsp;</span><br>
&nbsp;
<hr></td>
								</tr>
								<tr pardot-repeatable="" style="" class="">
									<td align="left" class="bodyContent" pardot-data="link-color:#3771c8;" pardot-region="body_content00" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: &quot;Helvetica Neue&quot;, Helvetica, Arial, sans-serif; font-size: 14px; line-height: 21px; text-align: left; padding: 20px; background: rgb(249, 247, 237);" valign="top">
									<h1 style="color: #202020 !important; display: block; font-family: Helvetica; font-size: 26px; font-style: normal; font-weight: bold; letter-spacing: normal; line-height: 26px; margin: 0; padding-bottom:10px; text-align: left"><span style="font-size:28px;"><span style="color:#3771c8;">Happy New Year!</span></span></h1>
									<br>
									<span style="font-size:16px;">Thank you for reading and for being part of our community this year. Wishing you a happy (and secure) New Year. See you in 2027!<br>
									<br>
									From all of us at ISRG</span></td>
								</tr>
							</tbody>
						</table>
						<!-- // END BODY --></td>
					</tr>
					<tr>
						<td align="center" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; mso-table-lspace: 0pt; mso-table-rspace: 0pt;" valign="top"><!-- BEGIN FOOTER // -->
						<table border="0" cellpadding="0" cellspacing="0" id="templateFooter" style="-ms-text-size-adjust: 100%; -webkit-text-size-adjust: 100%; background-color: #f9f7ed; border-collapse: collapse !important; border-top-color: #f9f7ed; border-top-style: solid; border-top-width: 1px; mso-table-lspace: 0pt; mso-table-rspace: 0pt" width="100%">
							<tbody>
								<tr style="">
									<td align="left" class="footerContent" pardot-data="" pardot-region="footer_content01" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: Helvetica; font-size: 10px; line-height: 15px; text-align: left; padding: 0px 20px 20px; background: rgb(249, 247, 237);" valign="top"><br>
									​​​Internet Security Research Group<br>
									548 Market St, PMB 77519<br>
									San Francisco, California<br>
									94104-5401</td>
								</tr>
								<tr style="">
									<td align="left" class="footerContent original-only" pardot-data="" pardot-region="footer_content02" style="text-size-adjust: 100%; color: rgb(80, 80, 80); font-family: Helvetica; font-size: 10px; line-height: 15px; text-align: left; padding: 0px 20px 20px; background: rgb(249, 247, 237);" valign="top"><a href="{{Unsubscribe}}" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; color: #606060; font-weight: normal; text-decoration: underline;">unsubscribe from all emails</a>&nbsp;&nbsp;&nbsp;<a href="{{EmailPreferenceCenter}}" style="-webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; color: #606060; font-weight: normal; text-decoration: underline;">update subscription preferences</a>&nbsp;</td>
								</tr>
							</tbody>
						</table>
						<!-- // END FOOTER --></td>
					</tr>
				</tbody>
			</table>
			<!-- // END TEMPLATE --></td>
		</tr>
	</tbody>
</table>
<br>
<!--
          This email was originally designed by the wonderful folks at MailChimp and remixed by Pardot.
          It is licensed under CC BY-SA 3.0
        -->
</body>
</html>
