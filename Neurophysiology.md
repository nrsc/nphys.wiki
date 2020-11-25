Much like electrical currents driven by electrons, the fundamental
principles of neuronal communication are governed by Ohms law (V = IR).
Investigating physical systems in biology (biophysics) at the neuronal
level relies on many of the fundamental principles of electrical
currents that are taken advantage of in the electronics we are familiar
with. The major difference though, is that the neuronal circuitry is
alive and adaptable.

### So what do we mean by biophysical?

Simply put, combing principles of the biological and the physical
sciences to characterize biological systems at any level.

For example:

> The biological properties of cell membranes, comprised of long chain
> fatty acids and a polar head, form an exceptionally effective
> insulator against charged particles passing between the intracellular
> and extracellular space. A neuron expending energy can take advantage
> of this selectively permeable membrane, and manipulate the ratio of
> positive to negative ions inside of its cellular environment,
> generating a volage potential that it can then utilize.

Voltages dictate currents moving from point A to point B across
resistance, but in this case instead of electrons through copper wire,
currents are carried by ions in solution. Electrical signals are
converted to chemical ones through release of neurotransmitter, and
receptors respond to pass along signals that can alter the activity and
fate of a neuron. Throughout all this, the cell employs a number of
biophysical attributes, utilizing membrane embedded proteins to act as
resistors, capacitors, and transistors, giving the neuron its own unique
biophysical characteristics.

### Ways of investigating biophysical properties of neurons and neuronal systems.

Observing human neurophysiology used to be as simple as a doctor hitting
the patellar tendon of the knee to observe basic reflexes in the leg.

Ultimately, the goal is to understand how neurons and neuronal systems
work in humans, but obvious difficulties can limit the ability to
investigate neurons in humans at the single cell level or within intact
biological networks. Therefore, model systems are employed to undersand
the basic principles of neuronal communication, neurons in disease
states, and the brain in general. This helps us build our understanding
of neuroscience, by developing theories that can be tested and applied
to the human condition. These practices in the past are what allow us to
now utilize methods observing human brain brain activity using methods
such as EEG, with the ultimate goal of decoding that information.

First we need to imagine all the different ways that we would want to
look at neuronal systems.

<!---
either through wire or solution. The signal this current carries can be modulated by passing it across certain type resistance

## Usage
Neurophysiology experiments generally require collecting many individual data files and keeping track of a large number of methodology variables. In fact, often times methodology variables will go over look during analysis, simply because  and and it can be difficult to  

Performing neurophysiology experiments almost always requires paying close attention to the response while also retaining relevant information for later analysis. Knowing what is relevant comes through practice, and the hands on nature of neurophysiology makes it is easy to potentially loose track of or misrepresent important information.

While many commercial software packages support options for viewing and analyzing evoked responses (i.e.pClamp, Patchmaster), there is often little focus on creating complete project constructs that allow for cross platform development of a0 project, including documentation, data organization, and eventually compiling the work into a single presentable document. 

Running an experiment with the help of R enables us to ensure that consistency is maintained throughout all avenues of the experimental procedure, and that we can easily look back on our data and find new ways to apply the same methods of analysis to each new piece of collected data.
It also allows us to easily re-examine our entire dataset without going back to each individual abf or dat file, by compiling all of the relevant information into one place. 


This package is optimized towards maintaining an organized project data, so you can access and present it on a moments notice during a discussion, similar to how you may show off pictures of your kids at the backyard bbq.  
We want to be able to able to interact with the data, and effeciently incorporate updated analysis into our ongoing project. The goal is to have easily reproducible access to analyzing our complete dataset, while simplifying updating the entire project.  
Too often I see students set their cursors, measure the slope, copy the output into excel, then never look at that data again. 


### The first step: using the nphys package to build a project directory.

Typical project builds are templates for certain types of projects being run, and contents will vary based upon the needs of the project, but the basic components remain the same. We are going to begin by building the project `EXA` (for example) by simply calling the built in function `nphys::build_proj("EXA")`

Projects and project directories are labeled `proj` followed by (generally 3) letter identifiers that are short and easy to reference. `e.g. projEXA`. It is optimal to maintain project directories immediately downstream from where your tilde is assigned `e.g. "~/projEXA`. To find out what directory your tilde is assigned to type `setwd("~")` in your console, followed by `getwd()`. Reassigning your working directory to your project directory will then be as simple as executing `setwd("~/projEXA")`

> Heads up! This will change your working directory and if you do not change it back, you may encounter errors when trying to work within the project. 



%helping to manage large data sets in a way that presents comprehensive summaries that can be rapidly updated and observed from many different angles.


This package is currently geared towards field long-term depression (LTD) experiments and whole-cell patch-clamp experiments, but will continue to be updated as more example datasets and methodologies become available.



Using the nphys packages while running an experiment is simple   

--->
