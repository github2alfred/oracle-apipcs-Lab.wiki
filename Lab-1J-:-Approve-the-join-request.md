Login to API Management portal using URL https://129.157.XX.XX/apiplatform/gateways and Navigate to this path –  Gateway>>Test>> Nodes>>Requesting tab page and approve the join request

![](https://solutionsanz.files.wordpress.com/2018/03/approvejoinreq.jpg)

Once approved request will move from “Requesting” to “Active” tab page.

![](https://solutionsanz.files.wordpress.com/2018/03/approvedjoin.jpg)

That’s it, Now Logical gateway aks Gateway been installed and also mapped the gateway node which will process the runtime transactions.

Now, when we create a new API in API Management portal we will be getting option to select this gateway node and deploy this API there.

This gateway nodes will be keep synchronized with API Management portal to get any new API definition etc. and will make changes straight away. The synchronization duration user can change as per their desire. In my environment I have kept 2 seconds, so gateway nodes can keep polling any new API changes from Management portal and will make it active at Gateway node level.