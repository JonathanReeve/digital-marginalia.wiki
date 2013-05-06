Digital Marginalia
==================

Jonathan Reeve - jpr226@nyu.edu

Rob Koehler - rdk252@nyu.edu

With the advent of electronic texts we have gained new ways of reading,
yet we have lost a valuable facet of paper texts: the ability to write
in the margins and share those writings with others. This project
proposes to develop a social literary annotation engine, a web
application that will allow users to add marginalia to a public-domain
text and to start conversations with other readers in the margins. Users
will be able to upvote comments they believe are helpful or insightful,
and downvote those that aren’t, similar to sites like
[Reddit](http://www.reddit.com) or [Stack
Overflow](http://stackoverflow.com).  Users will also be able to control
what comments and annotations they want to see, allowing for a flexible
and customizable reading experience.

Users will be able to generate reputation points based on the number of
upvotes they’ve received on their comments, similar to the system used
by [Stackexchange](http://stackexchange.com/). Those with high
reputations will gain certain privileges, like the ability to directly
fix errors in a text, or moderate comments. This will encourage users to
write more comments and better comments, thereby incentivizing
participation.

This engine will also be unique in its versioning capabilities. Users
will be able to compare different versions of a text, highlight the
differences, and annotate particular versions. This is not
new--technologies have long existed to allow for version comparison--but
we intend to bring combine this feature with social annotation to make

The applications of an engine like this, in and out of the classroom,
would be extremely useful for literary study. Uses include:

1.  Matching existing literary criticism with the passages (or lines,
    words) it discusses. Users will be able to link passages with
    journal articles or secondary sources, so that students studying a
    particular passage will be able to see at a glance what literary
    critics have written about that passage.
2.  Pointing out typographic errors in a digital edition. Existing
    electronic editions of print works are often created using OCR, and
    are too often filled with typos. Our webapp will allow users to flag
    errors, effectively crowdsourcing the process of proofreading.
3.  Linking to other web pages or documents that provide historical or
    literary context.
4.  Creating critical analytics: Our engine will allow for the exact
    tracking of what sections, lines, or words of a text draw the most
    critical, analytical, and editorial annotations, allowing users to
    visualize these activities in a “heat” map of the document.

How We Hope to Solve the Shortcomings of Existing Projects:
-----------------------------------------------------------

There are a number of existing projects with similar goals, yet many
lack essential features or succumb to serious design flaws. For an
in-depth critique of these other projects, see [[Other Annotation Projects]]. In short, we
hope to solve the problems posed by other engines through adherence to
these core principles:

1.  Development Openness and Collaboration. Unlike many other similar
    projects, this project will be completely free and open-source, with
    the source code released on Github under the GPLv3. This will foster
    collaboration from other institutions or individuals, and allow
    other institutions to create their own versions. Developers from
    Princeton University and the University of Victoria have expressed
    interest in collaborating with us on this project.

1.  Annotative specificity. Most existing annotation websites allow
    users to annotate paragraphs, but what happens when a user wants to
    discuss a particular word or phrase from a text? This project will
    allow for users to annotate individual words and phrases--a method
    which would be necessary for discussing a text as dense as, say,
    James Joyce’s Ulysses.
2.  Evaluative ability. No existing annotation engine allows users to
    upvote or downvote annotations. We believe that adding this ability
    to evaluate comments will be a useful organizational criterion and
    an important pedagogical tool.
3.  Versioning and textual editing. Built-in to our webapp will be the
    ability to compare versions of a text and highlight differences--a
    useful feature for textual scholars. Users with sufficient
    reputation points will also be able to engage in direct textual
    editing. Crowdsourcing proofreading in this way will hopefully work
    towards producing more accurate electronic editions than have been
    previously possible.
4.  Static and Dynamic Display: Our webapp will allow users to control
    what comments will be displayed to them in order to allow for
    different interactions with the text based on the user’s particular
    needs and interests.

Technical Details:
------------------

1.  Text: We plan to use archival-standard TEI XML texts as the basis
    for our electronic editions. Unlike ePub, plain text, XHTML, and
    other text formats, TEI XML is the accepted archival standard format
    for literary works, and will help to keep this project
    standards-compliant and future-proof. No existing social annotation
    engines are currently built on TEI XML.  
2.  Core: We plan to build off of existing work being done at MIT’s
    Hypermedia Studio, an open-source project with many of the same
    goals as ours. We have been in dialog with MIT about our respective
    plans, and are confident that our project diverges from theirs
    sufficiently to necessitate a new version. Hypermedia Studio
    Annotation is coded with Ruby on Rails, a modern, modular language,
    and uses standards such as the W3C Annotation Standard and the Open
    Knowledge Foundation’s annotation standard. This guarantees
    forward-compability and interoperability with other systems.
3.  Interface: We plan to ensure that our engine will function across
    browsers and operating environments, including both traditional and
    tablet devices. Our goal is to create an environment that is
    accessible and flexible as possible.

Budget:
-------

The grant award will be used to pay one programmer for the period of one
or two semesters to actively develop this web application, and to pay
the web hosting fees.

Proposed breakdown for $2000 budget:

1.  $60-$120: One year of web hosting and domain name registration
    from a hosting company with SSH/Linux capabilities such as
    HostGator.
2.  ~$1900: Programmer, at $19/hour for 100 hours. (At 10 hours /
    week for 10 weeks, this works out to roughly one semester.)
