The Used Oil LCA model includes a small number of built-in scenarios describing different aspects of the base model.  The tool also allows users to create their own scenarios by creating an *authorized connection.*  

In the long term, authorization will be performed in a conventional Web-enabled manner, using a scheme that establishes a user's identity via an authentication service such as [[OAuth | http://oauth.net]].  Authentication for the Used Oil LCA tool will ultimately be implemented by CalRecycle.

## Interim Authorization Scheme

For the time being, authorization is provided by the use of a passphrase embedded in the URL path used to access the tool.  This is known as "cheesy auth" because it provides essentially no protection for private data.  Users identify themselves by providing a particular authorization string; however, any person who knows the string may use it without providing proof of identity.

In order to access the tool with an authorization string, modify the URL in the address bar to include an *auth parameter* containing the authorization string:

    Unauthorized connection:

    http://...address.../#/home

    Authorized connection:

    http://...address.../#/home?auth=my-passphrase

where the text 'my-passphrase' is replaced with the actual passphrase.  If the passphrase is found in the database, then the connection is linked to a particular "scenario group" and the user is allowed to create and edit scenarios in that group.

The "sandbox" passphrase is the 7-letter string `4e49337`, providing access to a commons that includes access to a public scenario group.  

## Getting Authorized

Presently, if an authorization string is provided, the web service checks to see if the string is listed in the database associated with a particular scenario group.  If it is, the connection is assumed to come from a user authorized to edit scenarios in that group (like I said, cheesy).  If it is not, the connection is treated like a public connection and is not authorized to create or edit any scenarios.

To have a new user inserted in the database, please contact the tool maintainer at bkuczenski_at_ucsb_dot_edu.

It is also possible to communicate directly with the service API to create a new user, but this is left as an exercise for the reader.

## Future Plans

As mentioned above, the ultimate plan is for authentication and authorization to be provided via OAuth, which would enable users to authenticate using their Facebook or Google credentials.

In the near term, it is desired to add a "settings" page to the app that would enable users to configure their server and authorization string without having to edit the URL manually (see [[This issue|https://github.com/uo-lca/FrontEnd/issues/11]]).  This has the added advantage of allowing a user to switch to different back-end providers as desired (in the case that multiple back-end providers exist).

It would also be easy to modify the web service to *automatically* create a new scenario group when it is presented with an unknown authorization string-- this would be an easy way to allow any public user to immediately create her own scenarios.  This is not presently implemented because of the potential for denial-of-service attacks.  

Hopefully a real auth system will be implemented soon.
