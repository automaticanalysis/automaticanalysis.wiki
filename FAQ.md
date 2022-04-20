## Automatic Analysis : Frequently Asked Questions

This FAQ provides information on a collection of topics that may require some clarification. Many of the questions here are covered in more detail in the aa manual found in elsewhere on the site. Even if you only need part of this information, it's helpful to skim the entire document to get a feel for the kinds of issues that arise when working with aa and the features that are available to address them. The more lengthy entries appear first.

TABLE OF CONTENTS

[What are some common additions to the parameter file?](#what-are-some-common-additions-to-the-parameter-file)<br>
[What processing options are available for BIDS input?](#what-processing-options-are-available-for-bids-input)<br>
[How do I specify model events when not using BIDS input?](#how-do-I-specify-model-events-when-not-using-bids-input)<br>
[Can I export my data to BIDS in aa?](#can-I-export-my-data-to-bids-in-aa)<br>
[What options are available for defining model contrasts in aa?](#what-options-are-available-for-defining-model-contrasts-in-aa)<br>
[How do I define a secondlevel model?](#how-do-i-define-a-secondlevel-model)<br>
[Does aa offer nonparametric modeling?](#does-aa-offer-nonparametric-modeling)<br>
[What is a stream?](#what-is-a-stream)<br>
[How do I rename a stream?](#how-do-i-rename-a-stream)<br>
[Where can I find a list of parameters that can be customized for a given module?](#where-can-i-find-a-list-of-parameters-that-can-be-customized-for-a-given-module)<br>
[How do I refer to a module when more than one instance of the module appears in the tasklist?](#how-do-i-refer-to-a-module-when-more-than-one-instance-of-the-module-appears-in-the-tasklist)<br>
[How does aa know which modules in a tasklist have finished processing?](#how-does-aa-know-which-modules-in-a-tasklist-have-finished-processing)<br> 
[How do I force aa to rerun part of the analysis?](#how-do-i-force-aa-to-rerun-part-of-the-analysis)<br>
[How do I set up aa for Matlab multicore operation?](#how-do-i-set-up-aa-for-Matlab-multicore-operation)<br>
[Can I use aa on a computing cluster?](#can-i-use-aa-on-a-computing-cluster)<br>
[What is a provenance map?](#what-is-a-provenance-map)<br>
[What is a branched tasklist?](#what-is-a-branched-tasklist)<br>
[What is aa garbage collection?](#what-is-aa-garbage-collection)<br>
[What is stored in my home aa directory?](#what-is-stored-in-my-home-aa-directory)<br>
[What is a module domain?](#what-is-a-module-domain)<br>
[How should I process data collected using sparse sampling?](#how-should-I-process-data-collected-using-sparse-sampling)<br>
[What are some good aa programming and data practices?](#what-are-some-good-aa-programming-and-data-practices)<br>


### What are some common additions to the parameter file?

A minimum aa parameter file can be created using the create_default_parameterfile utility. However, additions to this file will eventually be required for general aa use. These will depend on the types of analyses you plan to implement, the data you intend to use, and even your programming style. As such, here we review the overall organization of the parameter file and identify settings that are commonly customized.

An aa parameter file is formatted using standard XML syntax. It contains five main sections: 1) directory conventions, 2) options, 3) acquisition details, 4) GUI controls, and 5) timeouts. The overall organization is as follows:

<?xml version="1.0" encoding="utf-8"?>
<aap xmlns:xi="http://www.w3.org/2001/XInclude">
    <xi:include href="/path/to/.../aap_parameters_defaults.xml" parse="xml"/>
    <local>

		<directory_conventions>
			directory naming
			third-party software setup	
			Matlab toolbox setup
		</directory_conventions>

		<options>
			NIFTI4D
			autoidentify
			multicore and cluster setup
		</options>

		<acq_details>
			root directory for analysis
			subject and session selection
			numdummies
		</acq_details>

		<gui_controls>
			text message colors
		</gui_controls>

		<timeouts>
			scheduler settings
		</timeouts>

    </local>
</aap>

The xi:include specifies a base parameter file (usually a default parameter file included in the aa distribution) followed by a local block where customization appears. Generic entries are included here that characterize each section. Parameters in the directory conventions block generally relate to file system settings, the options block defines runtime settings, acquisition details include data-related settings, settings in the GUI controls block affect the appearance of text messages, and the timeouts block includes parameters that control scheduler behavior. You may customize entries in none, some, or all of these. It is common practice to change settings affecting all of your analyses in the parameter file but include any analysis-specific settings in the userscript. 

Even though over 200 parameters are defined, you will generally only need to customize a handful. The most common are presented below.

directory conventions

Many entries in the directory_conventions block are used to set up thirdparty software. For example, consider the addition of FSL. There are four FSL-related parameters that can be customized:

	<fsldir>/usr/local/fsl</fsldir>
	<fslshell>bash</fslshell>
	<fsloutputtype>NIFTI</fsloutputtype>
	<fslsetup></fslsetup>

These specify the FSL install directory, the shell that FSL will run in, the type of output files FSL should generate, and an FSL setup script. Specify the toplevel FSL install directory for fsldir, not the directory where the executable lives. That is, the shell command which fsl should return <fsldir>/bin/fsl. If this setting is incorrect, aa will throw an error the first time it attempts to use an FSL function or template file in your analysis. Note NIFTI is uppercase even though, officially, the acronym is not. The fslsetup parameter is a full pathname to a shell script that will run before aa executes any FSL command and implements additional FSL initialization. If none is required, the field is left empty as shown here. 

FYI: XML tag descriptors ("desc=") and typedefs ("ui=") are omitted here for clarity. At minimum, you must include a typedef for a tag and it's good practice to also include a descriptor. For example, the fsldir entry shown above is properly entered as:

	<fsldir desc='Path to FSL' ui='dir'>/usr/local/fsl</fsldir>

You should retain these modifiers in the entries appearing in your custom parameter file. See any sample parameter file provided in the aa distribution (directory: aa_parametersets) for more examples.

Matlab Toolboxes

Setup for other third-party software is similar to the FSL example shown above. However, Matlab toolboxes use a different specification based on a Matlab class interface. After downloading the toolbox you wish to use, add a toolbox entry to the parameter file that includes the name and location of the toolbox. Here is an example for the BrainWavelet toolbox:

	<toolbox ui='custom'>
		<name ui='text'>bwt</name>
		<dir ui='dir'>/path/to/BrainWavelet/toplevel/directory</dir>
	</toolbox>

Here, name is the name of the class interface name for the toolbox and dir is the location of the downloaded toolbox code. A collection of class interfaces is provided in aa_tools/toolboxes. These have the format xxxClass.m, where xxx is a three letter designation chosen for the toolbox (bwt, in this example). Currently about a dozen toolbox classes are defined. If a toolbox of interest is not listed, you will need to create a class interface for it (or request one from the aa dev team).

Another category of entries in the directory convention block are parameters used for file organization. The data and results directories are specified using the rawdata and analysisid parameters. These are often set in the userscript. The results directories can also be tagged using the analysisid_suffix parameter. This adds the specified suffix to the name of the results directory which is sometimes done in a branched analysis to more easily identify results from a given branch. There are a number of parameters of the form *dirname and subject_directory*; these appear to be older options that have been largely superseded by BIDS input. The protocol_* entries define scanner protocols used in the automatic identification of DICOM files. 

Other settings you may need to customize in the directory settings section include linux_shell which defines the shell aa should use when running Unix commands (options: csh, tsch, bash, or zsh), reportname which defines the name of the aa report file (default: report.html) and T1template which identifies the location of the SPM T1 template (modules that require this information will also look in a default location if the template cannot be located from this setting). A number of parameters (e.g., poolprofile, qsub, condorwrapper) are related to multicore and cluster processing.

Entries in this section you probably will never need to change include parallel_dependencies (used by the scheduler) and remote file system setup if you are not using a remote file system. The remaining entries in the directory conventions block include a number of parameters defined for a specific analysis, project, or installation. These may be removed in a future aa release.

options

Many options block parameters relate to data formatting or file system setup. The NIFTI4D parameter indicates all NifTi files should be written as a single 4D file. The alternative is a collection of 3D files, each containing a single brain volume. The  autoidentify* settings are used for automatic type identification when processing DICOM input. The two choose_* parameters specify which T1 and/or T2 images to use if more than one is present. If the hardlinks parameter is set, aa will use hard links instead of copying files between module directories (i.e., when making the output from one module available as the input to another). This will result in substantial disk savings, but hard links are not available on some systems. 

Another group of options parameters controls the setup of multicore and cluster programming. If the Matlab Parallel Computing Toolbox is installed on your machine, it is straightforward to set up aa to use the PCT.  Setting up aa on a computing cluster is more involved. See your site administrator for assistance.  

If you wish to receive an email when an analysis finishes (or doesn't finish), you can enter an email address in the email parameter. The verbose parameter controls the amount of information aa writes to the Matlab command window during an analysis.

Finally, there are parameters in the options block you will probably never need to change. This includes the aaworker* parameters which control scheduler behavior, parameters defining required version numbers, and settings related to specialized applications such as searchlight and realtime analysis. 
	
acquisition details

Several settings in the acq_details section typically appear in the userscript. This includes the root directory for results and also fields in the subjects and sessions subsections which are usually set by aas_processBIDS (if using BIDS data) or another aa data utility.

Other settings here allow you to modify the processing of functional data. A nonzero numdummies specifies the number of initial volumes to be discarded when an epi file is read.  Similarly, topscannernumber specifies the maximum number of volumes that will be read. If specifying numdummies , you may also need to set the boolean correctEVfordummies so that aa will adjust specified event onset times in the model.

Two settings allow you to modify the session definition. The boolean combinemultiple will combine multiple "visits" into multiple sessions of a single visit (so aa will combine all data into a single design matrix with multiple sessions rather than creating multiple models each containing one session). 

Finally, the selected_sessions parameter allows you to include only a subset of sessions in the model. The data is entered as an integer array (e.g., [2 4 6]) and will select the sessions in the order added (if using aas_processBIDS, sessions are ordered alphabetically by name).

GUI controls
timeouts

Customization is usually not required for parameters in the gui_controls or timeouts sections. 

More information on parameter file settings can be found at in the aa reference (see sidebar).


### What processing options are available for BIDS input?

The general calling convention of aas_processBIDS is as follows:

	aap = aas_processBIDS(aap,[sessions],[tasks],[subjects],[regcolumn])

Parameters listed in square brackets are optional. If these are omitted, all tasks, subjects, and sessions in the dataset are input. Otherwise, you may use these parameters to only process a subset of the data. (The parameter regcolumn has a different kind of function and is described later.)

Use of the parameters is most easily explained through an example. Consider OpenNeuro dataset ds000114. This dataset contains ten subjects (sub-01 through sub-10) performing five different tasks (finger-foot-lips, covertverb, overtword, overtverb, line_bisection ) repeated in two sessions (sess-test and sess-retest).

A subset of subjects is selected by passing a cell array of subject identifiers:

	aap = aas_processBIDS(aap,[],[],{'sub-01','sub-07'});

This usage would result in processing only subjects sub-01 and sub-07. Per Matlab syntax rules, an empty array is passed for the two parameters (sessions and tasks) which precede subjects in the function call; default values will be used for these variables (i.e., all sessions and tasks will be processed for the two subjects).

We analyze a task subset by passing a cell array for the task parameter:

	aap = aas_processBIDS(aap,[],{‘finger-foot-lips’});

This usage of aas_processBIDS will result in processing of only the finger-foot-lips motor task (for all subjects and sessions). 

Finally, we select a session subset by passing a cell array for the session parameter:

 	aap = aas_processBIDS(aap,{'sess-test'});
 
Options can be combined as needed. For example:

	aap = aas_processBIDS(aap,[],{‘coverb’},{'sub-01','sub-07'});

would process both sessions of the "coverb" task only for subjects 01 and 07.

The regcolumn parameter  

According to the BIDS specification, event information in a BIDS dataset should be organized as a collection of plaintext tsv files each having a minimum of four columns: 1) event onset (i.e., latency since start of scan), 2) event duration, 3) event auxiliary information, and 4) event type. These columns must be labeled onset, duration, weight, and trial_type. The tsv may contain additional columns defining alternate or auxiliary event information. For example, trial_type may be L or R to indicate a left- or right-hand button press and the tsv might include a column that appends response information (e.g., L_correct, L_incorrect, R_correct, and R_incorrect). 

By default, aas_processBIDS uses the column labeled trial_type for the event definition. If you wish to use alternate data as the event type, pass the column label to aas_processBIDS in the regcolumn parameter. For example:

	aap = aas_processBIDS(aap, [],[],[],'scored_response');

would process all tasks, subjects, and sessions in the data using the column labeled scored_response for the event type. Any value may be passed (as long as the label exists in the tsv file). Note regcolumn is a character variable, not a cell array.

FYI: Public BIDS data is notorious for violating the BIDS specification. Although aa attempts to accommodate common transgressions, you will sometimes need to edit the files or file contents of a BIDS dataset in order to use it. Running a BIDS validation tool is often helpful in diagnosing errors caused by bad BIDS formatting.

BIDS Event Name Modification

The tsv files in public BIDS datasets often use poor event naming practices that may result in runtime errors. To address this, aa provides four options for modifying event names during BIDS import. The fields are self-explanatory:

	aap.acq_details.stripBIDSEventNames = true; % strip special characters from event names
	aap.acq_details.omitNullBIDSEvents = true; % do not add "null" events to the model
	aap.acq_details.convertBIDSEventsToUppercase = true; % convert event names to uppercase
	aap.acq_details.maxBIDSEventNameLength = max; % truncate event names to max characters

Set these fields prior to calling aas_processBIDS.

Finally, you can opt out of BIDS event specification altogether when importing BIDS data:

	aap.acq_details.omitBIDSmodeling = true; % do not process tsv data

Although this option may seem counterintuitive as it requires you to explicitly define events in your userscript, it allows you to implement models in your analysis such as parametric modulation that are supported by aa but are not yet part of the BIDS standard.

FYI: These options may be moved from acq_details into name-value pairs passed to aas_processBIDS in a future release.


### How do I specify model events when not using BIDS input?

Modeling requires the specification of events and contrasts. Automatic Analysis automatically defines model events when using BIDS input. However, for non-BIDS data (or if opting-out of automatic BIDS event definition), you will need to define model events explicitly in your userscript. 

The aa utility used to define model events is aas_addevent:

	aap = aas_addevent(aap, moduleID, subjectID, sessionID, event-name, onsets, durations);

The input parameters are the aap structure, the module for which you are defining the event (this will almost always be aamod_firstlevel_model), the subject and session identifiers, a label (name) used to refer to the event (e.g., when subsequently defining contrasts), and a vector of onsets and durations. 

Consider the following example: 

	aap = aas_addevent(aap,'aamod_firstlevel_model_00001', 'sub-01', 'sess-test', 'listen', [42:84:546], 42); 

These are the events used in the SPM chapter 30 tutorial analysis (these were defined automatically in the tutorial by aas_processBIDS). The task consists of listen events starting at 42 seconds and repeating seven times on 84 second intervals with a duration of 42 seconds. The sessionID that appears must have been previously defined in a call to addsession (either explicitly in the userscript or implicitly by aas_processBIDS). 

FYI: See sub-01_task_auditory_events.tsv in the tutorial dataset for the BIDS definition of the model events.

The addevent utility also accepts wildcards for module, subject, or session. For example, we can specify the above event for all subjects and sessions in the experiment using one call to addevent:

	aap = aas_addevent(aap, 'aamod_firstlevel_model_00001','*', '*', 'listen', [42:84:546], 42); 

We may define events for all instances of aamod_firstlevel_model that appear in the tasklist by wildcarding the module name:

	aap = aas_addevent(aap, 'aamod_firstlevel_model_*','*', '*', 'listen', [42:84:546], 42); 

Multiple module instances are common in branched pipelines. However, the wildcard syntax works even if there is only one instance of the module in the tasklist.

FYI: aas_addevent also offers parametric modulation. See comments in aas_addevent.m for more information.


### Can I export my data to BIDS in aa?

Yes. Export to BIDS is done using aa_export_toBIDS, which will reformat the analysis data so that it is BIDS compliant. The function can be run either standalone or be included at the end of a userscript. See comments in aa_export_toBIDS.m for more information. 

### What options are available for defining model contrasts in aa?

A contrast is added to the model using the aa utility function aas_addcontrast:

	aap = aas_addcontrast(aap, module, subject, session, definition, label, type);

Call aas_addcontrast once for each contrast to be defined. The parameters are the aap struct, the module name for the contrast (this will almost always be aamod_firstlevel_contrasts), a subject and session identifier, the contrast definition and label, and finally the contrast type (either 'T' or 'F').

A simple listen>rest t-contrast was defined in the tutorial analysis:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','sub-01','sameforallsessions',1,'L_G_R','T');

In general, however, more complex contrasts may be required in a model. To accommodate this, aas_addcontrast recognizes a number of options for module, subject, and session selection, as well as an alternative syntax for contrast definition.

Module selection

If a contrast module appears more than once in the tasklist, you must indicate the instance to which the contrast applies. The two most common option is to select all instances using an asterisk wildcard (e.g., aamod_firstlevel_contrasts_*). Alternatively, you may select specific module instances by appending the module ordinal suffix to the module name (e.g., aamod_firstlevel_contrasts_00003).  Modules are numbered in order of appearance, starting from the beginning of the tasklist. Note the suffix is five digits and the leading zeros are required.

Subject specification

Pass a single identifier or a cell array of identifiers to select a single subject or subset of subjects. Alternatively, the contrast will be defined for all subjects if the '*' wildcard is passed as the subject identifier. 

FYI: A second-level model can only be run if all subjects have the same first-level contrasts.

Session specification

A number of keywords are recognized by aas_addcontrast to assist session selection.

If the specifier sameforallsessions is used, the defined contrast will be applied to all sessions in the data. Alternately, a subset of sessions can be selected using the "sessions:" keyword, followed by the session name. For example:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','sessions:SESS01', ...

will define this contrast only for session SESS01. Separate multiple sessions with a plus sign:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','sessions:SESS01+SESS03', ...

You can specify a single session using the singlesession keyword, but the effect is the same as using the sessions keyword followed by a single session.

FYI: Session names must be UPPERCASE to use the sessions or singlesession option.

A final session selection option is uniquebysession. This applies the contrast definition to the entire design matrix (i.e., across all sessions) which may be the only way a contrast can be defined when sessions contain unique events. The option is discussed in a later section.

Contrast Definition Using a Coefficient Vector

Simple contrasts are usually defined by passing a vector of coefficients. For example, the model used in the tutorial analysis included a single event ("listen"), so the vector [1] was passed to aas_addcontrast to define the contrast "listen>rest" (note the scalar 1 was passed rather than [1] to avoid a Matlab warning about unnecessary vector syntax. The effect is the same). 

If the task had included two events -- say, listen and ignore -- we could define contrasts "listen>ignore" by passing [1 -1], "listen<ignore" using [-1 1], an omnibus contrast [0.5 0.5] and so on. An F-contrast is specified by passing a matrix of coefficients rather than a vector, and indicating the contrast type as 'F' rather than 'T'.

Each coefficient in the contrast vector multiplies the corresponding column of the design matrix. As such, you must know what events are defined in each session and the order in which they appear. As a rule, events are added to the model in alphabetical order. However, best practice is to confirm event ordering by examining the design matrix. A jpeg of the design matrix is saved by the aamod_firstlevel_model (you may need to run a report to generate this). Run a preliminary analysis up through the first-level model, then review the design matrix. After confirming your contrasts are correct, restart the analysis. Automatic Analysis will skip completed modules in the pipeline and run the remainder of the analysis.

FYI: aas_addcontrast will automatically zero-pad a given contrast vector if additional columns appear in the design matrix. This accounts for nuisance regressors such as head motion parameters estimated during realignment. (Both appear in the tutorial analysis. As such, the contrast [1] was really shorthand for [1 0 0 0 0 0 0], with the vector automatically padded to a length of seven to account for the six motion parameters appearing in each session.) Automatic Analysis also pads the contrast vector to account for constant columns SPM adds as the final (right) columns of the design matrix. 

FYI: Due to layout restrictions, SPM does not label all of the columns in the design matrix figure. This can make it difficult to verify the column ordering. Your version of aa may save a list of regressors in the plaintext file REGRESSORS.txt in the results directory for aamod_firstlevel_model. Alternatively, you can verify the columns of the design matrix by loading the SPM structure from stats/SPM.mat under the module results directory and examining the fields in SPM.xX.

uniquebysession

The coefficient vector  passed when using the uniquebysession option is applied across all columns of the design matrix. This is useful when sessions contain unique events. For example, assume there are two sessions in the experimental, the first having listen events and the second having ignore events. The contrast "listen>ignore" would be defined as:

	cvec = [ 1 0 0 0 0 0 0  -1 0 0 0 0 0 0   0 0 ];

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','uniquebysession', cvec,'L_G_I','T');

You must account for nuisance regressor columns when using the uniquebysession option. In this example, we've assumed the six head motion estimates appear as nuisance regressors, so each session is padded to a total length of seven. Two zeros are then added to the end of the vector to account for the two constant columns that appear in the model (one for each session). Because aa will automatically pad any contrast vector to the full width of the design matrix, some typing could be saved by specifying cvec as [1 0 0 0 0 0 0 -1]. However, specifying the full vector decreases the chance for error.

Contrast Definition Using an Event String Specifier

An alternative to using a coefficient vector to define a contrast is to identify a weighted combination of events using a character string specifier. The general syntax is:

	(+/-)NxEVENT [ | (+/-)NxEVENT... ]

where EVENT is the name of an event and N is a positive (+) or negative (-) weight applied to the event. Multiple events are included by separating entries with a vertical bar. For example, the [1] listen event shown in the previous section could equivalently be specified as '+1xLISTEN'using an event string specifier. The [1 -1] "listen>ignore" contrast would be specified as '+1xLISTEN|-1xIGNORE'. aa will scan the design matrix for each of the named events and apply the specified weight, with(nuisance regressors being zero-weighted. You may find use of an event string specifier to be more convenient than the other available options for contrast definition.

FYI: Event names must be UPPERCASE to use an event string specifier. If using BIDS input, be sure to set the aap.acq_details.convertBIDSEventsToUppercase flag.

Miscellaneous Contrast Programming Issues

We conclude with a few quirks to note when defining contrasts in aa. In no particular order:

• Avoid the use of whitespace and special characters such as > and < in contrast labels as these can create unpredictable interactions with the file system. 

• aamod_firstlevel_contrasts provides an option to automatically scale contrast vectors by the number of sessions. This is set by the module parameter scalebynumberofsessions. The default is 1 (true). That means, say, if you supply the contrast [1 -1 0] and there are four sessions in the data, the contrast vector that will be passed to SPM is [0.25 -0.25 0]. Usually this makes no difference in the results, but scaling can become an issue when comparing across conditions or analyses.

• aa generates contrasts automatically for second-level modeling (an omnibus contrast defined for each contrast defined at the first level). As such, you will not define contrasts for aamod_secondlevel_contrasts except in some specialized applications. Note you can only run a second-level model if all subjects have the same first-level contrasts.

• If you programmatically define a contrast vector in Matlab, be sure to create a row vector, not a column vector. A typical approach is to create a zero vector and fill in the nonzero entries as needed. Be sure to initialize with zero(1,dim) not zero(dim,1).

• If using BIDS data, your userscript must call aas_processBIDS before defining model contrasts (because aas_processBIDS reads the tsv files that define the model events). 

• Sessions with missing events may cause a runtime error depending on your contrast definition. This can happen in tasks involving a scored response if a subject never responded correctly (or incorrectly) in a particular session. A workaround is to include a single instance of the missing event in the last frame of the session. Due to the sluggishness of the HRF, the effect on the model fit will be negligible.

• Like aas_addevent, aas_addcontrast offers options not discussed here (e.g., contrast weighting). See comments in aas_addcontrast.m for more information.

- aamod_firstlevel_contrasts saves a number of diagnostic files to the results directory, including a graphical summary of the model contrasts. These are useful to verify correct contrast definition.

• Note naming: It is aas_addcontrast (singular) but aamod_firstlevel_contrasts (plural).

• The example userscripts in the code distribution provide more examples of contrast definition.


### How do I define a secondlevel model?

For a second-level model, aa automatically generates a "T > 0" activation map, a "T < 0" deactivation map, and an F map ("T <> 0") for each contrast defined at the first level. Images of the three maps are saved at the top level of aamod_secondlevel_threshold_XXXXX as:

	diagnostic_CNAME_Group_Mean_Activation_VIEW.jpg
	diagnostic_CNAME_Group_Mean_Deactivation_VIEW.jpg
	diagnostic_CNAME_Group_Mean_VIEW.jpg

where CNAME is the contrast name and VIEW is overlay_0, overlay_1, or overlay_2 for collections of axial, sagittal, coronal, or axial sections, and render for the standard SPM six-view surface render. The map data are written to the named contrast directory under group_stats. The thresholded maps are saved as thrF_0001.nii, thrT_0002.nii, and thrT_0003.nii. The corresponding unthresholded maps (copied or linked from aamod_secondlevel_contrast) are spmF_0001.nii, spmT_0002.nii, and spmT_0003.nii.


### Does aa offer nonparametric modeling?

Yes. Automatic Analysis implements nonparametric modeling for second-level analysis using FSL randomise. See the modules aamod_secondlevel_randomise and aamod_secondlevel_randomise_threshold. Note FSL must be installed to use these modules.


### What is a stream?

Data transfer between modules is handled for you by aa. Each module takes data as an input, processes it, then makes the processed version of the data available to other modules as an output. Internally, this is implemented using a data abstraction called a stream. From your perspective, a stream is a label used to refer to a type of data appearing in the tasklist. For example, aa refers to the structural and functional data as the "structural" and "epi" streams, respectively. The same stream name is used throughout the analysis even though the data for the stream may have been altered. For example, the functional data is altered by realignment but both the input and output to the realignment module are referred to as the "epi" stream. This simplifies the analysis of data dependencies. 

If an input stream required by a given module is not created as an output stream by some other module, the analysis will halt and aa will inform you of the missing stream. Pipeline design in aa is largely an effort of identifying a collection of modules that create an unbroken chain of streams connecting an input to a result of interest.

FYI: Stream handling is implement using plaintext files in each module directory. These have names:
 
	stream_[streamname]_inputto_[modulename]
	stream_[streamname]_outputfrom_[modulename]

These files are used by the scheduler to associate a file in the module directory with the named input or output stream. Although the contents can be viewed using an editor, you should not modify them. 


### How do I rename a stream?

The data dependencies defined in a tasklist as written sometimes require modification.

By default, an input stream for a given module is taken from the closest module appearing previously in the tasklist that generates the stream as an output. For example, aamod_segmentation_multichan uses the structural stream from aamod_reorienttomiddle_structural because that is the first module that precedes it in the pipeline that has the structural stream as an output. Sometimes this is not the correct choice. For example, on exit aamod_firstlevel_model replaces the epi stream with the model residuals. As such, the aa scheduler will assign the residuals as the epi input of any module appearing after aamod_firstlevel_model in the tasklist. This may be a correct assignment for some modules. However, for others -- a second instance of aamod_firstlevel_model, say -- you likely intended the epi input to be the processed functional data not the model residuals.

Fortunately, it is possible to customize stream assignment in the userscript using aas_renamestream. Take as an example the above case of a second instance of aamod_firstlevel_model appearing  in the tasklist. We need to explicitly assign its epi input. This is done as follows:

	aap = aas_renamestream(aap,'aamod_firstlevel_model_00002','epi','aamod_smooth_00001.epi');

The passed parameters are the aap struct, the module which requires stream renaming, the name of the stream to be renamed, and the new source of the stream. Here we assume smoothing was the final operation applied to the functional data prior to modeling. The syntax used to identify the stream output by a specific module is modulename.streamname. The module name must include its numerical identifier suffix.

FYI: You rename output streams by including an 'output' tag as the final parameter passed to aas_renamestream. However, input stream renaming is generally more common.

FYI: You can determine if a stream is renameable by the appearance of an isrenameable modifier on the stream name in the module header.

Placeholder Streams

Stream renaming is also used in modules that define a generic placeholder stream with an expectation that the proper stream name will be passed to the module at runtime. For example, the module aamod_LI_firstlevel implements a placeholder input stream (literally named "placeholder") because we may want to perform a lateralization analysis on different kinds of inputs. The selection is made in the userscript. For example:

	aap = aas_renamestream(aap,'aamod_firstlevel_LI_00001','placeholder','firstlevel_spmts');

will analyze the first level t-map. However, we could have selected the beta map:

	aap = aas_renamestream(aap,'aamod_firstlevel_LI_00001','placeholder','firstlevel_betas');

The appropriate choice depends on the analysis of interest.

FYI: Some modules that implement a placeholder stream use a standard default name such as epi or structural. This allows the module to be used as-is if the placeholder happens to be the stream you want to process while retaining the option to reassign the stream if it is not.


### Where can I find a list of parameters that can be customized for a given module?

The full set of parameters and their default value defined for a given module can be found in the module's XML header. 

Occasionally, a parameter will not include a default value. For example, you can explicitly set the repetition time (TR) in aamod_firstlevel_model (aa usually determines the repetition time automatically from the data, but some data file formats omit this information). However, there is no such thing as a "default" TR, so none is assigned in the module header. 

If a required module parameter is not set, a runtime error will occur.


### How do I refer to a module when more than one instance of the module appears in the tasklist?

When more than one instance of a module appears in the tasklist, you may need to refer to a specific instance (or all instances) when setting parameters in the userscript. Two coding approaches are available.

1) When passing a module to an aa utility, use a module ordinal suffix or wildcard: For example:

	aap = aas_addevent(aap, 'aamod_firstlevel_model_00002', ...
	aap = aas_addevent(aap, 'aamod_firstlevel_model_00004', ...

to define events for the second and fourth instance of aamod_firstlevel_model and:

	aap = aas_addevent(aap, 'aamod_firstlevel_model_*', ...

to define the event for all instances.

2) Use Matlab array indexing when setting multiple module parameters using the tasksettings field:

	for index = 1:numel(aap.tasksettings.aamod_firstlevel_model)
		aap.tasksettings.aamod_firstlevel_model(index).xBF.T0 = 1;
	end

Programming tip: Check that instances of the module exist in the tasklist to prevent a runtime error:

	if isfield(aap.tasksettings,'aamod_firstlevel_model')
		for index = 1:numel(aap.tasksettings.aamod_firstlevel_model)
			aap.tasksettings.aamod_firstlevel_model(index).xBF.T0 = 1;
		end
	end


FYI: When only a single instance of a module appears in the tasklist, the numerical suffix can be omitted when refering to it. For example, a contrast was defined in the tutorial analysis using:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts',...

and not

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts_00001',...

because aamod_firstlevel_contrasts appeared only once in the tasklist. However, the latter syntax would be acceptable.



### How does aa know which modules in a tasklist have finished processing? 

The aa scheduler writes a semaphore to the module directory having the name done_[modulename]. This file is created when the module exits and is how the scheduler determines which modules have run to completion (e.g., if a partially completed analysis is restarted).  


### How do I force aa to rerun part of the analysis?

When an analysis is started, aa examines the contents of the results directory tree (if it exists) and determines which modules in the tasklist have completed and so need not be re-run (it does so by checking for the existence of a "done" file flag in the module results directory). This usually occurs without issue. However, you may occasionally need to intervene and force some or all of the previously completed modules to rerun. This can happen after changing module options, making changes to the model definition (including events or contrasts), renaming streams, or changing files in a DICOM data collection -- that is, after making any change the scheduler can't detect by the absence of a done flag. If this occurs, aa will echo the usual informational messages to the command window then exit without rerunning the affected (or any) modules.

The fix is straightforward: simply delete the directory for any module you want to force aa to rerun. The schedule will rerun the module when the analysis is restarted, and also any affected modules based on the tasklist data dependencies. 

Of course, you can force the analysis to be rerun from scratch by deleting the entire results directory tree, but this is generally not an optimal solution.


### How do I set up aa for Matlab multicore operation?

Automatic Analysis has code that will allow you to run an analysis using multiple CPU cores on your machine. These resources are selected by the wheretoprocess field under aap.options. There are currently three options:

	aap.options.wheretoprocess = 'single';
	aap.options.wheretoprocess = ‘parpool';
	aap.options.wheretoprocess = ‘matlab_pct';

localsingle (the default) carries out the analysis on your local machine and parpool will run the analysis using the local multicore architecture. Additionally, matlab_pct is version of parpool that uses the Parallel Computing Toolbox.

Two other parameters are required:

	aap.directory_conventions.poolprofile = 'local';
	aap.options.aaparallel.numberofworkers = 12;

Selecting the optimal value for the numberofworkers (shown as '12' in this example) can require some trial and error. Theoretically, this should be the number of cores in your machine minus one (ignoring multithreading issues). However, the aa scheduling engine places further restrictions on the value and may exhibit unpredictable behavior if set too high.

If your machine has multiple CPU cores available (type feature('numcores') in the Matlab command window), there is little reason to not use parpool or matlab_pct instead of localsingle. This will provide a speed-up by about a factor of the number of cores. However, some modules do not generate graphics (e.g., diagnostic and QA figures) under multicore operation. This can be remedied by running reporting in localsingle mode after the analysis completes.

FYI: The aa scheduler works differently depending on the wheretoprocess option. Under localsingle, modules are run strictly in the order in which they appear in the tasklist. In multicore (and cluster) operation, the scheduler will runs modules when data dependencies are satisfied. This may not correspond to the order of the modules in the tasklist. It is possible one subject may run to completion while others are waiting for processors to become available.

### Can I use aa on a computing cluster?

Yes. Automatic Analysis provides options for submitting jobs to a computing cluster using several popular job schedulers including qsub, torque, and slurm. Use of a computing cluster offers a substantial speedup, but there is a nontrivial setup effort required. If you would like to explore this option, you will probably need to work with the system administrator of your local cluster. See the aa GitHub site for more information.

### What is a provenance map?

Automatic Analysis creates a graphical summary of the tasklist data flow called a provenance map. This consists of a schematic of the modules in the tasklist connected by labeled paths indicating input and output streams. The provenance map is generally helpful in verifying the correctness of a pipeline, although a complex tasklist may create a layout that is somewhat difficult to read. 

The provenance map is saved at the top level of the results directory in the file aap_prov.dot. The file is created at the start of the analysis (so you need not wait for an analysis to complete to review it). However, viewing the map requires a tool that can read the "dot" language syntax. In Linux and Windows, GraphViz works well. However, OS-X support for GraphViz is rather spotty. You may want to seek out alternative tools that can convert and display a dot file.


### What is a branched tasklist?

The aa tasklist parser recognizes a branching syntax that allows you to explore pipeline variations in a single tasklist. For example, the following excerpt includes two orderings of realignment and slice timing:

	<module>
		<branch>
			<analysisid_suffix>_realign_then_slicetime</analysisid_suffix>
			<module><name>aamod_realign</name></module>
			<module><name>aamod_slicetiming</name></module>
		</branch>
		<branch>
			<analysisid_suffix>_slicetime_then_realign</analysisid_suffix>
			<module><name>aamod_slicetiming</name></module>
			<module><name>aamod_realign</name></module>
		</branch>            
	</module>
		
After initial processing (not shown), two pipeline variations are introduced based on the order of realignment and slice timing. Automatic Analysis will run separate analyses using both orderings. Note all modules appearing after a branch is defined the tasklist will be run in both branches. This provides a convenient feature so that you need not paste copies of all the post-branch modules into each branch.

It is standard practice to include an analysisid_suffix tag in each branch. This will organize the output of the branches into separate named directories in the results directory. Note the usual rules for module numbering still apply -- this usually results in one results directory containing even-numbered modules and the other containing odd-numbered modules.

More information on branched tasklists can be found in the aa documentation.


### What is aa garbage collection?

Imaging analysis is a disk hog and aa is no exception: it generates multiple copies of (typically large) files throughout the analysis directory tree (although it will use links* when it can). If your disk space is tight, you may want to use aa garbage collection to delete duplicate files at the conclusion of an analysis. Include the following module at the very end of your tasklist:

	<module><name>aamod_garbagecollection</name></module>

As an alternative to garbage collection, some aa users prefer to monitor disk usage manually and delete old or unused analysis results as needed.

* due to arcane programming reasons, aa uses hard links by default. These appear to be file duplicates (the only way is identify a hard link is to examine the file inode number) but in fact no additional disk space is consumed. Hard links are known to create problems on some filesystems; you may opt out of hardlinks by setting the parameter aap.options.hardlinks to false (0).


### What is stored in my home aa directory?

Automatic Analysis assumes the default parameter file aap_parameters_user.xml is kept in the (hidden) directory named ".aa" in your home directory. Additionally, aa creates “worker” directories in ~/.aa to store temporary results. These directories will (eventually) be automatically deleted once they are no longer needed (you will see a message in the Matlab command window at the start of an analysis when this occurs). Occasionally the directories accumulate and you may want to delete them yourself. Doing so is generally harmless, but may increase runtime somewhat if a partial analysis is restarted.

### What is a module domain?

Each module has a domain that determines execution details. The three most common domains are study, subject, and session. A study-level module runs once per analysis, a subject-level module runs once per subject, and a session-level module runs once per session (i.e., once per session per subject per analysis). The general rule of thumb is that operations on functional data are session level, operations on structural data are subject level, first-level modeling is subject level, and second level modeling operations are study level. The implementation details are transparent to the user, but the terminology appears in some aa documentation and messages and so is mentioned here. A module's domain definition can be found at the top of the module's XML header.

FYI: A recent addition to aa is domain wildcarding, which allows a single module to be used in multiple domains depending on context (e.g., norming a functional image is a session-level operation; norming a structural image is a subject-level operation). The module domain is listed as "*" in the xml header. Be advised some users have encountered runtime errors in modules that use domain wildcarding (the error will mention "attempt to load stream failed"). You may need to edit the module's header so that it explicitly refers to "session" or "subject" domain, as appropriate.

### How should I process data collected using sparse sampling?

It is sometimes necessary to modify the HRF parameters aa passes to SPM for modeling. One example is sparse sampling, in which a stimulus (typically an auditory stimulus) must be presented between scans to avoid contamination by scanner noise. The HRF must be adjusted to account for the nonstandard timing of the response. 

The two HRF quantities of interest are xBF.T (the number of microtime bins) and xBF.T0 (the microtime origin bin number). The default value of xBF.T is 16 and typically does not need to be changed. However, when using sparse sampling, the value of xBF.T0 should be changed to 1 (the telltale sign that xBF.T0 is incorrect is that parameter maps aa generates are all blank). Include this line in your userscript:

	aap.tasksettings.aamod_firstlevel_model.xBF.T0 = 1;

If aamod_firstlevel_model appears more than once in the tasklist, you will need to change the parameter for each instance.


### What are some good aa programming and data practices?

1) Do not use special characters (!@#$%^&*()+{}[]\|><,.?/) or whitespace (space and tab) in identifiers. "Identifiers" include directory names, filenames, and event or contrast labels. In particular, do not use > or < or + or - in a contrast label. Instead, use G for >, L for <, p for +, and m for -. In fact, don't use any characters in identifiers except letters, numbers, and an underscore. The first character in an identifier should be a letter.

2) Do not use case-sensitive identifiers (e.g., tone and TONE to indicate soft and loud tone events). This is especially problematic under OS-X, wherein some system functions recognize case and some do not.

4) Include a leading zero in digits less than 10 (i.e., "subject_09" not "subject_9"). This will ensure consistent directory listing sort order.

5) Do not use excessively long identifiers. These tend to be difficult to read in figures and may create filenames that interact badly with the OS. Even if your file system can handle longer names, keeping identifiers shorter than 16 characters is generally a good idea; shorter than 8 is even better. 

6) Don't include empty rows or trailing blanks in tsv files. Indicate missing entries with NA or -1. Don't mix strings and numeric data in the same column. Don't mix tabs and spaces between entries. Don't use double spaces.

7) Be careful when cutting and pasting code examples from user guides (even this one!) into Matlab. Some editors use incompatible punctuation (e.g., smart quotes or em-dash) or add hidden formatting to text.

FYI: OpenNeuro contains many datasets that violate one or more of these rules (for example, embedding whitespace in event names). There are options for BIDS input in aa that can be used to correct some of the problems (such as stripping special characters from event names). However, the opportunity for errors remain.