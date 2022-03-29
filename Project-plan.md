## What project is this?
_What is the aim of your project? What question(s) do you want to answer with your research?_

The aim of this project is to recive a sequenced genome of a Durian (Durian zibethinus Musang King) fruit, as neither the fruit itself or any species in its subfamily Helicteroidae has been sequenced before. Two other species in the same order, Malvales, have been sequenced before though, and these are cotton and cacao. Durian fruit has both an interesting odor, an economic value and popular as food in some countries in the world. This makes the fruit interesting to investigate more. Something that can be tried to answer during this project is what genes causes the special odor of the fruit, and how the relationship to cacao and cotton looks, as well as how the processes of for example ripening works.
**Fler frågor att besvara???**

## Planned analyses to use
_What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?_

The analyses that will be performed, and in what order, can be seen in the figure below. Each left box represents the analysis and the right box beside reference to which software will be used for that analysis. Also, there is a hourglass in those steps that takes a lot of time to perform and therefore might be a bottleneck during the project.

**Lägg in bilden! Kolla så den stämmer med den beskrivande texten ovan! Kommentera ngt mer om bottlenecks!**

## Time plan
_What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? **When do you need to have finished running all the softwares so you can start to analyze the data?**_

Below the checkpoints that will be followed during the project are presented. From the start of this project plan, to the end of the presentation of the project.
1. 29/3: Project plan
2. 8/4: Compulsory computer lab
3. 19/4: Genome assembly
4. 28/4: Annotation
5. 11/5: RNA mapping
6. 13/5: Compulsory computer lab, be as finished as possible
7. 18/5: Hand in presentation + GitHub
8. 24/5: Give the presentation

## The data in the project
_What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)_
_Gör ett table med tissue och data_


## Organization during the project
_How will you organize your data? (see “Project Organization”)_

_**Göra spreadsheet med metadata! Get familiar with data!**_

The organisation of the working directory will be divided into two main folders. One folder for larger data were there is no possibility to edit the files. The other folder will contain code and smaller files such as figures and results. Subfolders will be created to structure the data in each of the main folders.

Some things will be keept in mind to keep a good organisation, that is...
* to use informative names.
* to begin figures with prefix "figXX" and outfiles with prefix "resXX" to keep the files in the order they are produced.
* The names will be structured in the way that symbolic links will be prefixed "->". Original files will stay with original names.
* SAM and FASTQ files will be compressed to save space. Compressed files will have the ending ".gz".