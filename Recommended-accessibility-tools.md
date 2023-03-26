These are tools that are recommended for accessibility testing

## Accessibility tools

* [**ARC Toolkit**](https://www.tpgi.com/) is recommended. It produces more false positives than AXE, but is still recommended.
* [**Axe Core**](https://github.com/dequelabs/axe-core) / [Axe Devtools](https://www.deque.com/axe/devtools/) for automated WCAG testing, though only catches about 30-40% of issues.
* [**Accessibility Insights for web**](https://accessibilityinsights.io/docs/web/overview/) is recommended. It uses _axe_ under the hood. It has a number of good tools. It lets you generate a full audit, too.
* **Lighthouse** is a Chrome native tool for accessibility testing, found under Developer Tools.
* [**Total Validator Pro**](https://www.totalvalidator.com/index.html) is a tool to semantically validate HTML.
* [**WAVE**](https://wave.webaim.org/) provides great accessibility testing tools - recommended especially for manual testing. Check the report for page [here](https://wave.webaim.org/report#/https://drunkenvalley.github.io/no-pressure/).

### Chrome tools

#### Accessibility tree

You can see the **Accessibility Tree** in Chrome by opening the **Developer Tools**, and under **Elements** you can find **Accessibility**. By clicking **Enable full-page accessibility tree** you can get an icon to toggle the Accessibility Tree on and off.

![image](https://user-images.githubusercontent.com/1728144/227777363-b611509c-0752-4eea-8732-b0505907fbc8.png)

#### Lighthouse

Chrome comes with Lighthouse. You can find it in **Developer Tools**.

![image](https://user-images.githubusercontent.com/1728144/227777405-af6007b9-b95f-402d-acc6-41c31581f279.png)

### Firefox tools

There are additional auditing tools in Firefox. Using them enables you to see things like contrast ratio, etc.

![image](https://user-images.githubusercontent.com/1728144/227777566-e047ff17-e057-4f47-a76e-a27b594ccd13.png)

## Screenreaders

* [**JAWS**](https://www.freedomscientific.com/products/software/jaws/) is the most commonly used screenreader, but is too expensive for non-subsidized users
* [**NVDA**](https://www.nvaccess.org/download/) is a great free alternative.
* **Voiceover** comes built in on Apple devices

### NVDA tips

Useful hotkeys:

* ⬆- previous line
* ⬇- next line
* ⬅- previous letter
* ➡- next letter
* `NVDA` + ⬇ - automatic reading
* `Ctrl` - stop reading
* `NVDA` + ⬆ - read this line
* `Ctrl` + ⬅- last word 
* `Ctrl` + ➡- next word
* `NVDA` + `F7` - element list
* `↹ Tab` - interactive elements
* `H` - headings
* `D` - landmarks
* `1`, `2`, `3`, `4`, `5`, `6` - respective heading level
* `F` - form fields
* `T` - tables
* `B` - buttons
* `K` - links
* `L` - lists