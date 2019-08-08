### Motivation
This page is primarily aimed at developers of xia2, especially those comparatively new to the project.
It serves two purposes:
* To demystify xia2 development by narrative exposure to the code base;
* To identify sources of mystification, with a view to eliminating them.

### Overview
When trying to make even small changes in xia2, it's easy for new (and not quite so new) developers to get lost and confused in the structure of the package.
In the absence of a definitive developer guide, it may be helpful to keep records of some guided forays into the thicket, including notes on some of the wildlife encountered and pointers to places where the undergrowth is so dense that it may pay to keep a machete to hand.

This page describes one such case study, an attempt to change the indexing behaviour of xia2 to make it more robust when handling small molecule data ([#321](https://github.com/xia2/xia2/issues/321)).
Some idiosyncrasies of design and some non-standard idioms in the code style are highlighted, with the hope that early familiarity may save others some head scratching and hair pulling when getting started.
In the longer term, collating frustrations such as these may perhaps serve as a focus for future refactoring efforts.

### Case study — mucking around with DIALS indexing for small molecule data
On beamline I19 at Diamond Light Source, the screening program [screen19](https://github.com/xia2/screen19) performs indexing using `dials.index` at an early stage in a crude data reduction routine.
If indexing fails at the first attempt, the default indexing parameters are altered to improve the chances of getting an indexing result.
Up to six successive indexing attempts are made until a successful indexing solution is found:

1. Run dials.index on the strong spots found with dials.find_spots. Nothing fancy. Usually works;
2. As per 1 but using dials.index max_cell=20;
3. As per 1 but using dials.index indexing.method=fft1d;
4. ⎫
5. ⎬ Re-run spot-finding with dials.find_spots sigma_strong=15, then repeat 1–3.
6. ⎭

This has been very successful and users want to see the same in xia2.
Let's make it happen!

### xia2 design principles
To start with, it helps to understand how xia2 has been designed to work... [more follows]
