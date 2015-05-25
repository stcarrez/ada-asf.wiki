Ada Server Faces allows to create web applications using the same pattern a the Java Server Faces (See JSR 252, JSR 314 or JSR 344).

  * The [Java Servlet](http://en.wikipedia.org/wiki/Java_Servlet) ([JSR 315](http://jcp.org/en/jsr/detail?id=315)) defines the basis for a Java application to be plugged in Web servers.  It standardizes the way an HTTP request and HTTP response are represented.  It defines the mechanisms by which the requests and responses are passed from the Web server to the application possibly through some additional filters.
  * The [Java Unified Expression Language](http://en.wikipedia.org/wiki/Unified_Expression_Language) ([JSR 245](http://jcp.org/en/jsr/detail?id=245)) is a small expression language intended to be used in Web pages.  Through the expressions, functions and methods it creates the link between the Web page template and the application data identified as beans.
  * The [Java Server Faces](http://en.wikipedia.org/wiki/JavaServer_Faces) ([JSR 314](http://www.jcp.org/en/jsr/detail?id=314) and [JSR 344](http://jcp.org/en/jsr/detail?id=344)) is a component driven framework which provides a powerful mechanism for Web applications.  Web pages are represented by facelet views (XHTML files) that are modelized as components when a request comes in.  A lifecycle mechanism drives the request through converters and validators triggering events that are received by the application.  Navigation rules define what result view must be rendered and returned.

Ada Server Faces gives to Ada developers a strong web framework which is frequently used in Java Web applications.
On their hand, Java developers could benefit from the high performance that Ada brings: apart from the language, they will use the same design patterns.

ASF provides a security framework which allows to protect web pages according to
some security policy.  This framework allows users to authenticate by using
[OpenID Authentication 2.0](http://openid.net/specs/openid-authentication-2_0.html).

[http://ada-asf.googlecode.com/svn/wiki/ada-server-faces.png]

This project relies on:

  * [Ada-EL](https://github.com/stcarrez/ada-el)
  * [Ada Util Library](https://github.com/stcarrez/ada-util)
  * [Ada Web Server](http://libre.adacore.com/libre/tools/aws/)
  * [XML/Ada](http://libre.adacore.com/libre/tools/xmlada/)

## Version 1.0.1   - Jul 2014
  * Fix minor configuration issue with GNAT 2014
  * Fix concurrent issues in facelet and session cache implementation

## Version 1.0     - Apr 2014
  * Add support for Facebook and Google+ login
  * Javascript support for popup and editable fields
  * Added support to enable/disable mouseover effect in lists
  * New EL function util:iso8601
  * New component `<w:autocomplete>` for input text with autocompletion
  * New component `<w:gravatar>` to render a gravatar image
  * New component `<w:like>` to render a Facebook, Twitter or Google+ like button
  * New component `<w:panel>` to provide collapsible div panels
  * New components `<w:tabView>` and `<w:tab>` for tabs display
  * New component `<w:accordion>` to display accordion tabs
  * Add support for JSF `<f:facet>`, `<f:convertDateTime>`, `<h:doctype>`
  * Support for the creation of Debian packages

[[NEWS Older news]]

## Documentation

  * [[Installation]]
  * [JSTL Tags](http://demo.vacs.fr/demo/jstl/view.html)
  * [Facelet Tags](http://demo.vacs.fr/demo/facelet/view.html)
  * [JSF Core Tags](http://demo.vacs.fr/demo/jsf/core/view.html)
  * [JSF HTML Tags](http://demo.vacs.fr/demo/jsf/html/view.html)
  * [Util Tags](http://demo.vacs.fr/demo/util/view.html)

## Tutorial

  * [Ada Server Faces Application Example part 1: the presentation](http://blog.vacs.fr/index.php?post/2011/03/21/Ada-Server-Faces-Application-Example)
  * [Ada Server Faces Application Example part 2: the Ada beans](http://blog.vacs.fr/index.php?post/2011/04/10/Ada-Server-Faces-Application-Example-part-2%3A-the-Ada-beans)
  * [Ada Server Faces Application Example part 3: the action bean](http://blog.vacs.fr/index.php?post/2011/05/02/Ada-Server-Faces-Application-Example-part-3%3A-the-action-bean)
  * [Ada Server Faces Application Example part 4: the server](http://blog.vacs.fr/index.php?post/2011/05/18/Ada-Server-Faces-Application-Example-part-3-the-server)