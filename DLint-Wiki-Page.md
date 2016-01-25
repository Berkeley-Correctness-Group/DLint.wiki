
#### Introduction

JavaScript is becoming one of the most popular languages, yet it is known for its suboptimal design. To effectively use JavaScript despite its design flaws, developers try to follow informal code quality rules that help avoiding correctness, maintainability, performance, and security problems. Lightweight static analyses, implemented in "lint-like" tools, are widely used to find violations of these rules, but are of limited use because of the language's dynamic nature. This paper presents DLint, a dynamic analysis approach to check code quality rules in JavaScript. DLint consists of a generic framework and an extensible set of checkers that each address a particular rule. We formally describe and implement 28 checkers that address problems missed by state-of-the-art static approaches. Applying the approach in a comprehensive empirical study on over 200 popular web sites shows that static and dynamic checking complement each other. On average per web site, DLint detects 49 problems that are missed statically, including visible bugs on the web sites of IKEA, Hilton, eBay, and CNBC.

**Authors:** Liang Gong, Michael Pradel, Manu Sridharan and Koushik Sen  

**Resources:** [Preprint](http://mp.binaervarianz.de/issta2015.pdf) in [ISSTA'15](http://issta2015.cs.uoregon.edu/) | [Presentation Slides](http://www.slideshare.net/JacksonGL/issta15-d-lintv3finalpublic) | [technical report](http://www.eecs.berkeley.edu/Pubs/TechRpts/2015/EECS-2015-5.pdf)

#### Try DLint on a VM
[A step-by-step guide for trying DLint on a virtual machine.](https://github.com/Berkeley-Correctness-Group/DLint/wiki/Try-DLint-on-a-Virtual-Machine)

#### Install DLint
Make sure that you have [node.js](https://nodejs.org/en/), [python 2.7](https://www.python.org/download/releases/2.7/) and [git](https://git-scm.com/) installed on your Mac OS, and [Install DLint](https://github.com/Berkeley-Correctness-Group/DLint#install-dlint)

#### Developer Guide
If you are interested in extending DLint framework, see this [wiki page](https://github.com/Berkeley-Correctness-Group/DLint/wiki/DLint-Developer-Guide).