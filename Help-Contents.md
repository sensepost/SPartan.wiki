* '-u' url (host URL to scan including HTTP/HTTPS)<BR>
* '-c' crawl (crawl the site for links (CTRL-C to stop crawling))<BR>
* '-f' frontpage (perform frontpage scans)<BR>
* '-k' keyword (scrape identified pages for keywords (works well with crawl))<BR>
* '-s' sharepoint (perform sharepoint scans)<BR>
* '--sps' (discover sharepoint SOAP services)<BR>
* '--users'(List users using Search Principals)<BR>
* '-r' rpc ((COMING SOON) execute a specified Frontpage RPC query)<BR>
* '-t' thread (set maximum amount of threads (10 default))<BR>
* '-p' putable (COMING SOON) find putable directories)<BR>
* '--cookie' (use a cookie for authenticated scans)<BR>
* '-d' download' (download pdf, doc, docx, txt, config, xml, xls, xlsx, webpart, config, conf, stp, csv and asp/aspx(uninterpreted))<BR>
* '-l' login (provide credentials for authentication to Sharepoint" ('domain\user:password'))<BR>
* '-v' verbose ("Render verbose output. By default SPartan will only render found resources.)<BR>
* '-i' ignore-ssl-verification' (Don't attempt to verify SSL certificates as valid before making a request. This is defaulted to false.)<BR>

**Example:**<BR>
'python SPartan.py -u https://www.target.com -f -s --sps -i -v'
