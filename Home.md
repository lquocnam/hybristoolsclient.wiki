See below for the links to the hRDT repositories. There are two subprojects, the API (hybris extension) and the console tool (a console wrapper).
 
Please don’t share the links (although they are public). Instead, please tell the others to contact me directly and I will send the same e-mail. The only reason is that it is the very early phase of this pet project and I would like to know end rs personally.

Basically this project is a PoC, just to conduct a feasibility study and check some assumptions/limitations/workarounds etc. So the code is not a good state and in some places it is awful and completely against my understanding of a good product (but it is working, of course). Every class in this package will be rewritten soon to meet my code quality expectations. The polishing phase has not started yet. Once it is started, I foresee that 90% of code will be rewritten completely.
 
Command line tools:
https://github.com/raliev/hybristoolsclient
 
Extension
https://github.com/raliev/hybristools
 
The utilities are in console folder of the first subproject. The API is in the second repository. No update is required, just put the extension name into localextensions.xml.
 
One change in the configuration is optional, but recommended: config/tomcat/tomcat_context.tpl:
 
Replace
 
<Context path="$contextPath" docBase="$contextDocBase" $!contextAdditionalAttributes>
With
<Context crossContext="true" path="$contextPath" docBase="$contextDocBase" $!contextAdditionalAttributes>
 
Any feedback/contribution is welcomed!