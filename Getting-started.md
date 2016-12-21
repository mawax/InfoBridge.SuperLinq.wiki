# Installation
In order to get started with SuperLinq simply install the NuGet package in your project:

_install-package InfoBridge.SuperLinq_

SuperLinq only works with the SuperOffice NetServer Services. Setting this up is out of scope for this document so make sure to read the [SuperOffice documentation](https://community.superoffice.com/documentation/sdk/SO.NetServer.Web.Services/html/40bfc55b-ba95-4af2-9f9f-c4eaf92c7299.htm). Note that you do not need to add the NetServer dlls and config file: this is done automatically by the [SuperOffice NetServer Services NuGet package](https://www.nuget.org/packages/SuperOffice.NetServer.Services/) that is referenced by SuperLinq.

After you verified that you have successfully authenticated with the NetServer services you can move on to the next section.

# Query a single table
