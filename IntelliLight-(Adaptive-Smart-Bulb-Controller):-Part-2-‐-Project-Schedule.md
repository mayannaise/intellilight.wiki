<p align=right>6<sup>th</sup> September 2022</p>

# Recap

In my previous blog, I introduced my project idea for the [Summer of Sensors Design Challenge](https://community.element14.com/challenges-projects/design-challenges/summer-of-sensors-design-challenge).

The project is a low cost, adaptive smart bulb controller using a proximity sensor and an ambient light sensor from [Vishay](https://uk.farnell.com/MarketingProductList?orderCode=2891909,3729610,2891899&amp;COM=e14c-summerofsensorsdesignchallenge-Wiki_970-&amp;CMP=e14c-summerofsensorsdesignchallenge-Wiki_970-&amp;osetc=e14c-direct).

The proximity sensor will be used to automatically turn the light on and off when the user sits down next to the light. The ambient light sensor will be used to control the brightness of the bulb to equalise with the ambient light level and reduce eye tension.

The purpose of today's blog is to outline the project schedule before the real work begins...

# Project Schedule

The following is a rough outline of what I will be doing each week. Some elements of this plan are subject to change depending on circumstances (e.g. lead time delay) and project progress (good or bad).

The plan is to complete a blog for each section below, so please stay tuned if any of the areas look interesting to you. As always, any comments, suggestions and advice are much welcomed.

<table cellpadding="9" cellspacing="0" width="100%">
<tbody>
<tr valign="top">
<td>
<p><b>Wk #</b></p>
</td>
<td>
<p><b>W/C</b></p>
</td>
<td>
<p><b>Title</b></p>
</td>
<td>
<p><b>Details</b></p>
</td>
</tr>
<tr valign="top">
<td>
<p>1</p>
</td>
<td>
<p>1<sup>st</sup> Sept</p>
</td>
<td>
<p>Planning and Research</p>
</td>
<td>
<ul>
<li>Create detailed project schedule for next 10 weeks</li>
<li>Component research/selection
<ul>
<li>micro-controller/processor</li>
<li>compatible smartbulb</li>
<li>power source (mains/DC/battery etc.)</li>
</ul>
</li>
<li>Integration research
<ul>
<li>protocols/technology (WiFi, Bluetooth, ZigBee, etc.)</li>
<li>smartbulb control commmand set (on/off, brightness, colour)</li>
<li>encryption</li>
</ul>
</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>2</p>
</td>
<td>
<p>8<sup>th</sup> Sept</p>
</td>
<td>
<p>Design</p>
</td>
<td>
<ul>
<li>System design (architectural and use-case diagrams)</li>
<li>High-Level SW Design (class diagram)</li>
<li>High-Level HW Design (block diagram)</li>
<li>Low-Level SW Design (sequence diagrams)</li>
<li>Low-Level HW Design (schematic diagram, EaglePCB)</li>
<li><i>Note: Diagrams will be drawn in Enterprise Architect and Visio</i></li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>3</p>
</td>
<td>
<p>15<sup>th</sup> Sept</p>
</td>
<td>
<p>Sourcing and Setup</p>
</td>
<td>
<ul>
<li>Create full BOM</li>
<li>Order components not included in the kit</li>
<li>Allow lead time for components</li>
<li>Setup SW development environment
<ul>
<li>install SW tools, debuggers, etc.</li>
<li>setup configuration control (GitHub)</li>
<li>setup SW project and trial building something</li>
</ul>
</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>4</p>
</td>
<td>
<p>22<sup>nd</sup> Sept</p>
</td>
<td>
<p>Build Prototype (Pt 1)</p>
</td>
<td>
<ul>
<li>HW build should be fairly straightforward</li>
<li>SW development will take up remaining time</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>5</p>
</td>
<td>
<p>29<sup>th</sup> Sept</p>
</td>
<td>
<p>Build Prototype (Pt 2)</p>
</td>
</tr>
<tr valign="top">
<td>
<p>6</p>
</td>
<td>
<p>6<sup>th</sup> Oct</p>
</td>
<td>
<p>Testing and Redesign</p>
</td>
<td>
<ul>
<li>Initial testing to prove out the design</li>
<li>Redesign any elements of HW and SW and retest</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>7</p>
</td>
<td>
<p>13<sup>th</sup> Oct</p>
</td>
<td>
<p>Printed Circuit Board (PCB)</p>
</td>
<td>
<ul>
<li>Design PCB (EaglePCB)</li>
<li>Manufacture/Order (2wk lead time)</li>
<li><i>Note: Depending on the complexity of the circuit, a PCB may not be required, will gauge when LLD is complete</i></li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>8</p>
</td>
<td>
<p>20<sup>th</sup> Oct</p>
</td>
<td>
<p>3D Printed Case</p>
</td>
<td>
<ul>
<li>Design 3D model (SolidWorks)</li>
<li>3D print it</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>9</p>
</td>
<td>
<p>27<sup>th</sup> Oct</p>
</td>
<td>
<p>Assembly and Test</p>
</td>
<td>
<ul>
<li>Populate PCB (or stripboard depending on complexity)</li>
<li>Assemble into 3D-printed case</li>
<li>Unit level (SW) testing</li>
<li>System level testing</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>10</p>
</td>
<td>
<p>3<sup>rd</sup> Nov</p>
</td>
<td>
<p>Calibration and Documentation</p>
</td>
<td>
<ul>
<li>Final calibration of the proximity and ambient light sensor</li>
<li>Tidy up code documentation (most of this will have been done during the development, but there&rsquo;s always a bit left to do at the end)</li>
<li>User manual (readme/latex format)</li>
</ul>
</td>
</tr>
<tr valign="top">
<td>
<p>11</p>
</td>
<td>
<p>10<sup>th</sup> Nov</p>
</td>
<td>
<p>Finishing Up</p>
</td>
<td>
<ul>
<li>Time to tie up any loose ends and get ready for project submission</li>
</ul>
</td>
</tr>
</tbody>
</table>

# Coming Next...

Thank you for your interest in this project and taking the time to read this blog!

My next blog will be a bit more technical as I will be summarising some of the component research undertaken, so please subscribe, stay tuned and check back for regular updates.