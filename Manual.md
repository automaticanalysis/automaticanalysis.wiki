= The components =
== Recipe: tasklist and parameters ==
A recipe describes what needs to be done. It comprises a [[Available_Tasklists | tasklist]], which specifies the set of processing stages (or modules) that need to be executed, and a set of parameters. 

[[File:aarecipe_iconic.png|link=Available_Tasklists]]

== The modules ==

aa has a modular design. Each module handles a single task, which may be peformed once per study, per subject or per session. Some of these modules are described in more detail below. All modules have a name that begins "aamod_" (e.g., aamod_realign). There are a few modules that process your input parameters or perform other setup tasks, which are run every time you launch an aa analysis. These are called "initialisation modules".

 aamod_checkparameters / aamod_evaluatesubjectnames

There are then many modules that perform processing of the MRI data, taking one or more input and producing one or more output. Some examples are

 aamod_realign / aamod_slicetiming / aamod_smooth

== The engine ==

The engine (usually via the aa_doprocessing command) takes a description of the tasks you wish to perform, and then runs the appropriate modules. It also provides a number of helper subroutines to support the modules (beginning aas_), and also some useful utilities such as the aa_benchmark command to measure analysis times, and the aa_report tool to generate an HTML summary.

= Specifying an analysis =

The components of the aa system are arranged in a hierarchy. At the top ''recipes'' describe whole processing pipelines and comprise a ''tasklist'' and some ''parameters''. You specify these in a "user script", which describes a single analysis.

The entire specification is contained in a single Matlab structure, usually called 'aap'. This has many elements, to store each of the parameters, and one that specifies the SPM default settings. The most important of these by far from the user’s point of view is the “[[#User Script|User Script]]” described in the next section. An overview of the different types of components is shown in this table:

{| border=1 width=800 cellpadding=4
! Component !! Example file !! Description !! File location !! Expertise (to write/modify)
|-valign="top"
|User  script || aa_user_cc_avtask.m ||  Sets up a description of the analysis to be performed. Selects a recipe, adds study specific information, and changes any defaults || User's directory || Beginner
|-valign="top"
|Tasklist || aap_tasklist_typical_fmri.xml || A description of the processing pipeline. || Centrally or User's directory || Beginner/Intermediate
|-valign="top"
|Module settings || aamod_firstlevel_model.xml || A description of the processing pipeline. || Centrally or User's directory || Beginner/Intermediate
|-valign="top"
| Module code || aamod_firstlevel_model.m || Run individual stages of processing || Centrally or User's directory || Some Matlab experience
|-valign="top"
| Parameters || aap_parameters_defaults.xml || Set of parameters to define process || Centrally || Advanced
|-valign="top"
| Engine || aa_doprocessing.m || Main automatic analysis engine, which controls module execution || Centrally || Advanced
|}


= User Script =
== Example (aa version 4.*) ==
aa version 4 will shortly be out of beta testing, and if you're new to aa, we'd recommend you start with this, as it offers many new features.

The following example will pre-process a single subject with a single session to the stage of smoothing.

----
```matlab
% Example aa version 4 user script
% Local processing, no modelling
% Rhodri Cusack, Cambridge Feb 2011

aa_ver4_devel

% Add the directory of this script to the top of the matlab path
addpath(fileparts(mfilename('fullpath')),'-begin');

% DEFINE STUDY SPECIFIC PARAMETERS
aap=aarecipe('aap_tasklist_fmri_noslicetiming_cbu32channel.xml');
% Directory for analysed data
aap.acq_details.root='/imaging/rhodri/camcan/cc_movie';
% Sub-directory for analysed data
aap.directory_conventions.analysisid='data';

% Define subjects, and EPI series number ordered as aas_addsession lines
% Single echo example: aap=aas_addsubject(aap,'CBU110011_*',{15,12,16});
% Multi echo example: aap=aas_addsubject(aap,'CBU110011_*',{[12:14], [6:10]});
aap=aas_addsubject(aap,'CBU110000_*',{6});

% One or more sessions
aap=aas_addsession(aap,'movie');

% How many dummies?
aap.acq_details.numdummies=0;

% SITE-SPECIFIC CONFIGURATION
aap=aas_localconfig(aap);
aap.directory_conventions.rawdatadir='/mridata/camcan';

% Do processing
aa_doprocessing(aap);

```
----

== Example (aa version 3.*) ==
Note, aa version 3 was designed for SPM 5. If you wish to use it with SPM 8, you must put in your user script:
```matlab
aas_localconfig_cbu_spm8(aap)
```

An example, which will process 2 subjects each with sessions up to and including normalisation is below:
```matlab
 % Automatic analysis
 % User master script
 % Rhodri Cusack MRC CBU Cambridge 2006-2010
 
 % (1) ANALYSIS RECIPE
 % General auto TR recipe; slice order Siemens product sequence default
 aap=aarecipe('aap_parameters_defaults.xml','aap_tasklist.xml');
 
 %    DO ANY LOCATION SPECIFIC CONFIGURATION
 %    IF YOU GET DATA FROM MORE THAN ONE SCANNER YOU MIGHT WANT TO HAVE MORE THAN ONE CONFIG SCRIPT
 %    THESE ARE FOUND IN [aa root directory]/config
 aap=aas_localconfig_cbu_spm8(aap);
 
 % (2) DEFINE STUDY SPECIFIC PARAMETERS
 aap.options.aa_minver=3.0; % will only work on aa version 1.0 or above
 
 % The study directory
 aap.acq_details.root = '/home/rhodri/pvs/cbu';
 
 % Add subjects and session numbers for EPI data
 %  the order of the sessions should match the order of the labels below 
 aap=aas_addsubject(aap,'*CBU0011/*',[11 10]);
 aap=aas_addsubject(aap,'*CBU0012/*',[10 11]);
 
 % Condition names for each session, must be same for all subjects
 aap=aas_addsession(aap,'memory');
 aap=aas_addsession(aap,'attention');
  
 % (3) SET ANY SPECIFIC SETTINGS 
  % Number of dummy scans at the start of each session
 aap.acq_details.numdummies=18;
 
 % (4) SET ANY SPM DEFAULTS IF NEEDED
 aap.spm.defaults.normalise.write.vox=[3 3 3];
 
 % (5) DO PROCESSING
 aa_doprocessing(aap);
 
```
----
The four sections you are mostly likely to need to change ([[#Choosing the recipe|1]], [[#Setting acquisition parameters|2]] and [[#Setting specific parameters distinct from defaults|3]]) are now discussed in turn.

NB: Be careful about changing the aa_user script after you’ve run part of an analysis. The problem with doing this is that if the changes you make would have affected the parts that have already been completed, you won’t be able to use the script to exactly recreate your data in future.

== Choosing the recipe ==

You must [[Available_Tasklists | choose a tasklist ]]

These are chosen with the line

```matlab
 aap=aarecipe('[parameter_XML]','[tasklist_XML]');
```
or 

```matlab
 aap=aarecipe('[tasklist_XML]');
```
if you want to use the default parameter set, aap_parameters_defaults.xml

for instance:

```matlab
 aap=aarecipe('aap_tasklist_typical_fmri.xml');
```
You can easily create and modify recipes, more details can be found in the [[Scripting#Recipes | Scripting section]].

== Setting acquisition parameters ==

You always need to do this, to tell the system which files to analyse. The essential lines with explanation and notes are these:

{| border=1 width=800
|-valign="top"
| aap.acq_details.root = '/cbu/scratch2/rhodri.cusack/newsimultaneous'; || Specifies the directory where the processed study data are stored. This directory should exist before you run the script.
|-valign="top"
| aap.acq_details.numdummies = 18; || Number of dummy scans at the start of each session that must be discarded.
|-
|}


To make it easy to see the correspondence between subject and session number, I now recommend subject names are added with the aas_addsubject command:

 aap=aas_addsubject(aap, ‘*CBU0011\*’, [5 6 7 8]);
 aap=aas_addsubject(aap, ‘*CBU0012\*’, [7 8 5 6]);

Similarly, add sessions with the aas_addsession command:

 aap=aas_addsession(aap,'memory');
 aap=aas_addsession(aap,'attention');

The full syntax of this command is in [http://www.cambridgeneuroimaging.com/autoDoc/aa_engine/aas_addsubject.html aas_addsubject], but the first string specifies the raw data for this subject (you may use wildcards) and the numbers in square brackets the series numbers for the EPI data. There should be as many of these are there are blocks, and their position within the square brackets relates to the block identity specified in aap.acq_details.sessions as described above.

By default, MPRAGE structural and GRE_FIELDMAPPING fieldmap scans are automatically detected. This will lead to an error if for some reason you have collected more than one fieldmap or structural scan for a given subject. In this case you can specify those scans which should be ignored in a final optional parameter. For example, if you wished to ignore aborted structural scans with series numbers 2 and 3, you might type:

 aap=aas_addsubject(aap, ‘*CBU0011\*’, [5 6 7 8], [2 3]);

A full list of parameters with descriptions is given in [[Manual_Reference#Individual_parameters | this section]].

= Changing the settings of a specific module =
The behaviour of each module is controlled by various settings. The defaults for these are defined in the module's .xml accompanying header. For example, '''aamod_slicetiming''' has the following xml:

<syntaxhighlight lang='xml'>
<?xml version="1.0" encoding="utf-8"?>
<aap>
  <tasksettings>
   <aamod_slicetiming domain='session' desc='SPM slice timing' modality='MRI'>
	 <TRs/>
	 <slicetime/>
	 <sliceorder></sliceorder>
	 <refslice>1</refslice>
     <inputstreams>
            <stream>epi</stream>  
            <stream>epi_header</stream>  
     </inputstreams>
     <outputstreams>
            <stream>epi</stream>
            <stream>sliceorder</stream>
     </outputstreams>
   </aamod_slicetiming>
  </tasksettings>
</aap>
</syntaxhighlight>


In aa version 4, these settings can be customised in one of three ways, described in turn below.

== (1) Modifying XML directly ==
Make a copy of the xml file in the directory containing your user script, perhaps with
<syntaxhighlight lang='matlab'>
>> copyfile(which('aamod_slicetiming.xml'),'.')
</syntaxhighlight>
So, for example, you could change the line
<syntaxhighlight lang='xml'>
	 <sliceorder></sliceorder>
</syntaxhighlight>
to
<syntaxhighlight lang='xml'>
         <sliceorder>32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1</sliceorder>
</syntaxhighlight>

The directory containing this script should be in the Matlab path above the aa directories. It will then be picked up in preference to the aa default.

== (2) Modifying settings in user script ==
All of the .xml headers get read in at the "aarecipe" stage of your user script. You may then modify the settings at any point before the aa_doprocessing command.

The task settings are stored in aap.tasksettings.[modulename].tasksettings. So, for example:
<syntaxhighlight lang='matlab'>
aap.tasksettings.aamod_slicetiming.sliceorder=32:-1:1;
</syntaxhighlight>

You may change the SPM default settings in a similar way, by modifying values in aap.spm using lines like the following:

 aap.spm.defaults.normalise.write.vox=[3 3 3];

The aap.spm.defaults structure gets copied into the GLOBAL “defaults” variable before running SPM functions.

== (3) Modifying in the tasklist ==
It can also be convenient to modify settings in the tasklist. In this way, they can change value half way through an analysis - for example, on one branch of a branched analysis. An example of this is here
[http://imaging.mrc-cbu.cam.ac.uk/svn/aa/versions/release-4.0-beta/aa_recipes_and_parametersets/aap_tasklist_branching_example3.xml]

= Getting ready to use AA =

Once you’ve started a Matlab/SPM session, type at the Matlab prompt the following to add the Automatic Analysis paths:

 >> aa_ver4_devel

== Running an analysis ==

Type the name of your [[#User Script|User Script]] to run it. When it starts, it runs several checks - warnings here give you advanced notice that your script may have problems at some stage.

== Restarting an analysis ==

To restart an analysis, just type the [[#User Script|User Script]] name again. It will start from where it left off.

== How do I force an analysis to start all over again? ==

Change to the study directory and delete the “done_aamod_studyinit” flag. For example, to run an analysis from the very start for all subjects, type the following at a UNIX prompt:

 cd /imaging/rhodri/mystudydir
 rm done_aamod_studyinit

== How do I force an analysis to start from a particular stage? ==

To track how far through the analysis it has got, the system writes small files in the form “done_[module name]”. Where a module has to be executed once per study, the "done_" file will be in the study directory. Where it has to be executed once per subject, it will be in the subject directory. Where it has to be done for every session, it will be in the individual session directories. If you delete one of these flags, then this stage and all others after it will be re-run.  Note it isn’t always completely obvious whether a module is once-per-subject (e.g., realignment) or once-per-session (e.g., slice timing), so it's worthwhile checking in advance. For instance, to rerun the analysis for subject CBU0011 from the realignment stage and all stages following it, type the following at a UNIX prompt:

 cd /imaging/rhodri.cusack/mystudydir/CBU0011
 rm done_aamod_realign

= Pitfalls - beware! =

== Check your data ==

Although the processing is automated, this doesn’t mean that things will never go wrong. Your data may have a problem – scanning glitches or excessive subject movement, for example – or there may be something wrong with the analysis. Just as you would when doing it by hand, you should check your data at various stages.

=== Diagnostic JPEGs ===

One way of checking your data is to check through the images dumped in the analysed study, subject and block directories. These files begin with “diagnostic_aamod” and have a “.jpg” suffix. Current output is all graphical, in the form of JPEG files. These may be viewed using a "Windows graphics viewer", or with "xv" on UNIX. Examples are listed in the table below:

{| border = 1 width=800
|-valign="top"
! Name !! File directory !! Description
|-valign="top"
| diagnostic_aamod_anato3d_rawmean || Session || raw mean as generated by anato3d
|-valign="top"
| diagnostic_aamod_anato3d_rawvar ||Session || raw variance as generated by anato3d
|-valign="top"
| diagnostic_aamod_tsdiffana || Session || output from tsdiffana
|-valign="top"
| diagnostic_aamod_realign || Subject || realignment display from SPM
|-valign="top"
| diagnostic_aamod_undist || Subject || evaluation of undistortion. Top pair of images are in distorted space and should be similar in shape and coregistered with each other. Left is distorted fieldmap magnitude, right is raw EPI. Bottom two images are in undistorted space and should be similar in shape and coregistered with each other, although not necessarily with the top two images.
|-valign="top"
| diagnostic_aamod_coreg || Subject || SPM output from coregistration of structural and undistorted EPI 
|-valign="top"
| diagnostic_aamod_norm || Subject || SPM output from normalisation
|-valign="top"
|}

----
[mailto:rhodri.cusack@mrc-cbu.cam.ac.uk Rhodri Cusack], MRC CBU, Cambridge. Thank you to Alejandro Vicente-Grabovetsky, Matthew Brett, Jessica Grahn, Daniel Mitchell, Rik Henson & Matt Davis, who contributed to the code and this manual.
