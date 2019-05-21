HybridOS Specification No. 01-C  
Topic: hiWebKit  
Author: Vincent Wei  
Category: App Framework  
Date: May 2019  
Status: Proposal

*Copyright Notice*

Copyright (C) 2019 [FMSoft Technologies]  
All Rights Reserved.

## Introduction

`hiWebKit`, a [WebKit] derivative, provides support for
[HybridOS View Markup Language], as well as the popular Web standards
and specifications such as HTML 5.x and CSS 3.

The name `hiWebKit` is an abbreviation for `Hybrid-WebKit`.

As an extension of WebKit, hiWebKit will support HVML and HTML
at the same time. Therefore, hiWebKit not only supports HVML, but also is
a great web engine.

## Main Development Work

1. The MiniGUI port of WebKit. Indeed, [FMSoft Technologies] had developed
MiniGUI port for an old WebKit release; you can refer to
[mDolphin Core](https://github.com/FMSoftCN/mdolphin-core).
This job consists of the following sub jobs:
   * Support for DRM and Linux event device in MiniGUI 4.0.x.
   * Support for EGL on MiniGUI (for OpenGL and OpenGL ES V2).
   * MiniGUI backend of Cairo (for hardware accelarated 2D graphics).
   * MiniGUI port of WebKit.

1. Support for HVML. This work involves modifying the HTML parser (`WebCore/html/`)
and adding some new interfaces to DOM (`WebCore/dom/`).

1. Support for some bulit-in view types. In hiWebKit, we will introduce
some general built-in view types for all HybridOS apps, including:
   * Container. A special view which can contain other views.
   * RecycleList. A recyclable list view which can be used to handle a lot
     of items but with a very low memory usage and a responsive interaction.
   * Animation. A simple animation formed by a set of static images.
   * CoverFlow. A cover flow formed by a set of static images.
   * DatePicker. A date (YYYY/MM/DD) picker with animated wheel effect.
   * TimePicker. A time (HH:MM:SS pm/am) picker with animated wheel effect.

1. A view type customization interface. Like browser plugin, the
developer can develop a view type for his/her own use by using the API
of hiWebKit.

1. Special support for the `file` scheme of URL to handle the in-core resource.

1. Special support to open another activity and send intent data to it.

1. Support for V8 JavaScript engine.

1. Support for the new HTML tags and new CSS specifications according to W3C.

## References

* [HTML 5.3]: Read the spec to understand the basic concepts about HTML, and
the parsing process of HTML documents.
* [DOM Specification]: Read this spec to understand DOM and the standard
interfaces of DOM.
* [WebIDL Specification]: Read this spec to know the syntax of WebIDL, which is
used to describe the interfaces of DOM.
* [CSS 2.2]: Read this spec to understand the basic concepts of CSS. Recommend
that to read some specifications of CSS Level 3 to know the key features of CSS 3,
for example, [CSS Box Model Module Level 3]. For all specifications or drafts
of CSS, you can refer to https://drafts.csswg.org/.

[Beijing FMSoft Technologies Co., Ltd.]: https://www.fmsoft.cn
[FMSoft Technologies]: https://www.fmsoft.cn
[HybridOS Official Site]: https://hybrid.fmsoft.cn

[MiniGUI]: http:/www.minigui.com
[WebKit]: https://webkit.org
[HTML 5.3]: https://www.w3.org/TR/html53/
[DOM Specification]: https://dom.spec.whatwg.org/
[WebIDL Specification]: https://heycam.github.io/webidl/
[CSS 2.2]: https://www.w3.org/TR/CSS22/
[CSS Box Model Module Level 3]: https://www.w3.org/TR/css-box-3/

[HybridOS Architecture]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Architecture
[HybridOS App Framework]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-App-Framework
[HybridOS View Markup Language]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-View-Markup-Language
[hiWebKit]: https://github.com/FMSoftCN/hybridos/wiki/hiWebKit:-An-WebKit-Derivative-for-HybridOS
[hiBus]: https://github.com/FMSoftCN/hybridos/wiki/hiBus:-A-Secure-Data-Bus-Mechanism
[HybridOS Foundation Class Library]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Foundation-Class-Library
[HybridOS Security Design]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Security-Design
[HybridOS Device Simulation Environment]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Device-Simulation-Environment
[HybridOS Code and Development Convention]: https://github.com/FMSoftCN/hybridos/wiki/HybridOS-Code-and-Development-Convention



