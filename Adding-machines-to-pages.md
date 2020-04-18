For this exercise, let's use the page for [Central Point PC Tools 1.03](/jeffpar/pcjs.org/blob/master/software/pcx86/util/other/pctools/1.03/index.md), which initially contained only a directory listing of the the diskette.

First, a bit of background: every page on the pcjs.org website is a Markdown file, usually named index.md, which contains some data at the top of the file called "Front Matter" that tells Jekyll -- the HTML page generator used by GitHub Pages -- some basic things about the page, like its title (`title`) and location (`permalink`) on the website.

The `Central Point PC Tools 1.03` page's Front Matter was originally very simple:

    ---
    layout: page
    title: Central Point PC Tools 1.03
    permalink: /software/pcx86/util/other/pctools/1.03/
    redirect_from: /disks/pcx86/tools/other/pctools/1.03/
    ---

So I inserted the following machine definition.  As the name implies, `machines` can contain more than one machine definition, but for this exercise, the page will contain only one machine, with an `id` of "ibm5150":

    ---
    layout: page
    ...
    machines:
      - id: ibm5150
        type: pcx86
        config: /configs/pcx86/machine/ibm/5150/cga/64kb/machine.json
        sizeRAM: 256
        testRAM: false
        autoMount:
          A:
            name: PC DOS 2.00 (Disk 1)
          B:
            name: Central Point PC Tools 1.03
        autoType: $date\r$time\rB:\rPCTOOLS\r
    ---

Then, in the body of the page, wherever you want the machine to appear, insert the following line:

    {% include machine.html id="ibm5150" %}

And that's it!

Any machine definition must include `id`, `type`, and `config` properties, and by convention, I always start the definition (the line with the hyphen) with the `id` property:

      - id: ibm5150
        type: pcx86
        config: /configs/pcx86/machine/ibm/5150/cga/64kb/machine.json

`id` is user-defined; machine IDs are not shared across pages *unless* you also use the `resume` property (which is a topic for another day).  `type` must be a recognized machine emulator type; "pcx86" indicates the PCjs IBM PC emulator.  And `config` should be the location of an existing configuration file; it's also possible to list all the configuration properties directly underneath the `config` property and not use an external file at all, and while that can be slightly faster in terms of page load speed, I prefer having reusable machine configurations.

Any other properties, such as `sizeRAM`, `autoMount`, etc, simply extend (or override, in case of a conflict) any properties present in the `config` file.

The `autoType` property is particularly handy, because it allows you to inject an initial set of keystrokes into the machine, to help kickstart a demonstration of the software, and it includes several enhancements, like the ability to inject the current date (`$date`) and time (`$time`).  Alas, until I have time to do a more thorough write-up on `autoType`, not to mention many other handy features, see this [PCjs blog post](https://www.pcjs.org/blog/2018/03/22/) for more details.

Config files come in two flavors: XML and JSON.  For this exercise, I used a JSON file, but support for JSON files is new for pcjs.org 2.0.  The original pcjs.org 1.0 website was built exclusively with XML files, which I must continue to support, since it would take some time to convert all those XML files.

Compare the [machine.json](/jeffpar/pcjs.org/blob/master/configs/pcx86/machine/ibm/5150/cga/64kb/machine.json) used above to its original counterpart [machine.xml](/jeffpar/pcjs.org/blob/master/configs/pcx86/machine/ibm/5150/cga/64kb/machine.xml) and you'll see what I mean.

Personally, I still prefer the XML format, because it succinctly describes not only how the machine components should be configured but also how (and in what order) they should be laid out on the page -- which is important for components with visual elements.  But the JavaScript world decided to fawn over JSON instead, and XML has become a second-class citizen.  Even Jekyll -- the Ruby-based page generator that GitHub Pages uses -- only allows my page templates to access JSON data files, not XML data files.  Bummer.