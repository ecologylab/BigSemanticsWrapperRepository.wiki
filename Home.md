It is possible that you want to work with semantics from a web site but BigSemantics has not yet provided support for that site. Don't worry, one of the advantages of using BigSemantics is that you can author your own wrapper and then be able to work with that site!

This section will show you how to author your own wrapper for an unsupported web site. First, you need to set up a development environment. Then, you will learn about the in-and-outs of wrappers: defining data structures, extracting semantics, and attaching presentation semantics and semantic actions. The Wrapper Dev Assist tool can help you handle some details.

===Tutorials===

* [[Check out code and set up development environment | Check out code and set up a development environment]]
* [[Tutorial on wrapper dev assist | Run the Wrapper Dev Assist]]
* [[Tutorial on data structure definition | Define data structures]]
* [[Tutorial on information extraction | Extract semantics]]
* [[Tutorial on semantic actions| Attach presentation semantics and semantic actions]]
* [https://github.com/ecologylab/BigSemantics/wiki/Tutorial-on-wrapper-dev-assist#wiki-viewing-extracted-semantics Visualize semantics in MICE]
* [[Tutorial on advanced wrapper features | Advanced wrapper features]]

Don't forget to use [/ecologylab/BigSemanticsWrapperRepository/pull/new/master Pull Requests] to share your wrappers to the world!
Please refer to the [wiki for cross-platform BigSemantics] (https://github.com/ecologylab/BigSemantics/wiki) for support.


===Recommended Tools===

These tools are not necessary but we have found them helpful in authoring meta-metadata. They help when locating information in a page's HTML and forming XPath expressions:

* If you use [https://www.google.com/intl/en/chrome/browser/ Google Chrome], we recommend using its built-in Developer Tools (accessible from menu).
** For XPath authoring, we recommend using <code>$x("XPATH-EXPRESSION-HERE")</code> in its JavaScript console, or the [https://chrome.google.com/webstore/detail/xpath-helper/hgimnogjllphhhkhlmebbmlgjoejdpjl XPath Helper] extension.
* If you use [http://www.mozilla.org/en-US/firefox/new/ Firefox], we recommend the [https://addons.mozilla.org/en-US/firefox/addon/firebug/ Firebug] add-on to help identify the parts of the HTML code which contain the information you need.
** For XPath authoring, use [https://addons.mozilla.org/en-US/firefox/addon/xpather/ XPather] or [https://addons.mozilla.org/en-US/firefox/addon/firefinder-for-firebug/ Firefinder for Firebug]. 

