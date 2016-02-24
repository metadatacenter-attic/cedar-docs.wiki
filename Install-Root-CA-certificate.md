In order to make the system work, and not have the warnings about invalid certificates, you should add the self-signed root certificate as a trusted ca.

Point your browser to the corresponding url for your environment:

* http://cert.metadatacenter.orgx - for local development
* http://cert.metadatacenter.net - for dev02 server

Click the link on the top of the page. The next steps differ for each OS and browser

###Firefox
A popup will be shown, displaying three checkboxes. Check all those, and click OK. You can visit the application now

###Chrome or Safari on OS X
* The file will be saved.
* Click on the saved file.
* The application called _Keychain Access_ will be launched.
* Locate the just added certificate (metadatacenter.net or metadatacenter.orgx). It should be either in _System_ or _login_ Keychain
* Open it by double-clicking it
* Expand the Trust branch on the top
* Change the dropdown labeled _When using this certificate:_  to _Always Trust_
* Close the popup
* You will be prompted for your password, provide it
* You should see the icon of the certificate having a white cross inside a blue circle.
* You are done