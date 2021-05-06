## May 5, 2021
### Presentation Notes
Possible outline and random notes about the presentation:
1.  Intro/Motivation
    * Learn C++, tools, learn more about AI and maze solving
2.  Project Setup
    * Tools you used: vim, git, GitHub, etc. - process notes
    * maze generation: types of mazes, tools for it, etc.
3.  First Attempt: Procedural Maze Solving
    * general overview of C solution, maybe a few things learned?
4.  Refactoring to OOP
    * example of objects you made, design
    * Lessons learned: pointer usage (more familiar with this project)
5.  Profiling Performance
    * discussion of Valgrind, hypotheses about which is better/worse, actual results/graphs
6.  Future Work
    * what would you do with an extra semester?
    * Anything that you wish worked but doesn't?

Each point can have a separate slide or section about the things you learned while tackling that particular point

### C++ Notes
To save something to a file, you are doing a process called [serialization](https://isocpp.org/wiki/faq/serialization).  It looks like Boost has a [serialization library](https://www.boost.org/doc/libs/1_47_0/libs/serialization/doc/index.html).

### Valgrind
Valgrind is the framework, there are apparently many plugins that use the framework, including things like callgrind and massif.  Callgrind can help measure runtime, while massif can measure stack and heap usage.
* [Tutorial on using callgrind](https://developer.mantidproject.org/ProfilingWithValgrind.html) -- I used the command `valgrind --tool=callgrind --dump-instr=yes --simulate-cache=yes --collect-jumps=yes ./maze out.txt`.
  * Even easier: `valgrind --tool=callgrind ./maze out.txt`
* [Tips for kcachegrind](https://kcachegrind.github.io/html/Tips.html)
* [Massif](https://valgrind.org/docs/manual/ms-manual.html) -- `valgrind --tool=massif --stacks=yes ./maze out.txt`

### Matplotlib
First, check out the [nice gallery of examples](https://matplotlib.org/stable/gallery/index.html).

Example of a graph:
```python
# Example from https://matplotlib.org/stable/gallery/pyplots/whats_new_98_4_legend.html

import matplotlib.pyplot as plt

ax = plt.subplot()
ax.set_title('Some Cool Data')
ax.set_xlabel('Something')
ax.set_ylabel('Something else')

plt.plot([1, 2, 3, 4], label='Alg.1')
plt.plot([10,12,26,59], label='Alg.2')
plt.plot([100,101,65,3], label='Alg.3')

leg = plt.legend(loc='upper center', ncol=2, mode='expand', shadow=True, fancybox=True)
leg.get_frame().set_alpha(0.5)

plt.savefig('output.png')

```
