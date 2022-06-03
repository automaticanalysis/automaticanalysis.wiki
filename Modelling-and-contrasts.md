## Statistical Modelling in aa

To analyse fMRI data, a multiple regression model is typically set up for each subject, which tries to explain the pattern of BOLD activity at each voxel by a combination of modelled hemodynamic responses (e.g., to the stimuli, responses, or particular cognitive demands). Specifying the model involves specifying the onset and duration of each of the occurrences of the events you wish to model.

### Tasklist additions

First-level modeling requires the following modules appear in your tasklist:

    <module><name>aamod_firstlevel_model</name></module>
    <module><name>aamod_firstlevel_contrasts</name></module>
    <module><name>aamod_firstlevel_threshold</name></module>

These implement modeling, contrast evaluation, and finally generate thresholded parametric maps for each defined contrast. However, definition of model evens and contrasts are typically implemented in the userscript.


### Event Definition in aa

If you are using BIDS data, the model events will be automatically be defined when the BIDS data is processed by `aas_processBIDS`. If not using BIDS (or if opting-out of automatic BIDS event definition), you will need to define model events explicitly in your userscript. 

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



### Contrast definition in aa
A contrast is added to the model using the aa utility function aas_addcontrast:

	aap = aas_addcontrast(aap, module, subject, session, definition, label, type);

Call aas_addcontrast once for each contrast to be defined. The parameters are the aap struct, the module name for the contrast (this will almost always be aamod_firstlevel_contrasts), a subject and session identifier, the contrast definition and label, and finally the contrast type (either 'T' or 'F').

A simple listen>rest t-contrast was defined in the tutorial analysis:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','sub-01','sameforallsessions',1,'L_G_R','T');

In general, however, more complex contrasts may be required in a model. To accommodate this, aas_addcontrast recognizes a number of options for module, subject, and session selection, as well as an alternative syntax for contrast definition.

_Module selection_

If a contrast module appears more than once in the tasklist, you must indicate the instance to which the contrast applies. The two most common option is to select all instances using an asterisk wildcard (e.g., aamod_firstlevel_contrasts_*). Alternatively, you may select specific module instances by appending the module ordinal suffix to the module name (e.g., aamod_firstlevel_contrasts_00003).  Modules are numbered in order of appearance, starting from the beginning of the tasklist. Note the suffix is five digits and the leading zeros are required.

_Subject specification_

Pass a single identifier or a cell array of identifiers to select a single subject or subset of subjects. Alternatively, the contrast will be defined for all subjects if the '*' wildcard is passed as the subject identifier. 

FYI: A second-level model can only be run if all subjects have the same first-level contrasts.

_Session specification_

A number of keywords are recognized by aas_addcontrast to assist session selection.

If the specifier sameforallsessions is used, the defined contrast will be applied to all sessions in the data. Alternately, a subset of sessions can be selected using the "sessions:" keyword, followed by the session name. For example:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','sessions:SESS01', ...

will define this contrast only for session SESS01. Separate multiple sessions with a plus sign:

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','sessions:SESS01+SESS03', ...

You can specify a single session using the singlesession keyword, but the effect is the same as using the sessions keyword followed by a single session.

FYI: Session names must be UPPERCASE to use the sessions or singlesession option.

A final session selection option is uniquebysession. This applies the contrast definition to the entire design matrix (i.e., across all sessions) which may be the only way a contrast can be defined when sessions contain unique events. The option is discussed in a later section.

**Contrast Definition Using a Coefficient Vector**

Simple contrasts are usually defined by passing a vector of coefficients. For example, the model used in the tutorial analysis included a single event ("listen"), so the vector [1] was passed to aas_addcontrast to define the contrast "listen>rest" (note the scalar 1 was passed rather than [1] to avoid a Matlab warning about unnecessary vector syntax. The effect is the same). 

If the task had included two events -- say, listen and ignore -- we could define contrasts "listen>ignore" by passing [1 -1], "listen<ignore" using [-1 1], an omnibus contrast [0.5 0.5] and so on. An F-contrast is specified by passing a matrix of coefficients rather than a vector, and indicating the contrast type as 'F' rather than 'T'.

Each coefficient in the contrast vector multiplies the corresponding column of the design matrix. As such, you must know what events are defined in each session and the order in which they appear. As a rule, events are added to the model in alphabetical order. However, best practice is to confirm event ordering by examining the design matrix. A jpeg of the design matrix is saved by the aamod_firstlevel_model (you may need to run a report to generate this). Run a preliminary analysis up through the first-level model, then review the design matrix. After confirming your contrasts are correct, restart the analysis. Automatic Analysis will skip completed modules in the pipeline and run the remainder of the analysis.

FYI: aas_addcontrast will automatically zero-pad a given contrast vector if additional columns appear in the design matrix. This accounts for nuisance regressors such as head motion parameters estimated during realignment. (Both appear in the tutorial analysis. As such, the contrast [1] was really shorthand for [1 0 0 0 0 0 0], with the vector automatically padded to a length of seven to account for the six motion parameters appearing in each session.) Automatic Analysis also pads the contrast vector to account for constant columns SPM adds as the final (right) columns of the design matrix. 

FYI: Due to layout restrictions, SPM does not label all of the columns in the design matrix figure. This can make it difficult to verify the column ordering. Your version of aa may save a list of regressors in the plaintext file REGRESSORS.txt in the results directory for aamod_firstlevel_model. Alternatively, you can verify the columns of the design matrix by loading the SPM structure from stats/SPM.mat under the module results directory and examining the fields in SPM.xX.

_uniquebysession_

The coefficient vector  passed when using the uniquebysession option is applied across all columns of the design matrix. This is useful when sessions contain unique events. For example, assume there are two sessions in the experimental, the first having listen events and the second having ignore events. The contrast "listen>ignore" would be defined as:

	cvec = [ 1 0 0 0 0 0 0  -1 0 0 0 0 0 0   0 0 ];

	aap = aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','uniquebysession', cvec,'L_G_I','T');

You must account for nuisance regressor columns when using the uniquebysession option. In this example, we've assumed the six head motion estimates appear as nuisance regressors, so each session is padded to a total length of seven. Two zeros are then added to the end of the vector to account for the two constant columns that appear in the model (one for each session). Because aa will automatically pad any contrast vector to the full width of the design matrix, some typing could be saved by specifying cvec as [1 0 0 0 0 0 0 -1]. However, specifying the full vector decreases the chance for error.

**Contrast Definition Using an Event String Specifier**

An alternative to using a coefficient vector to define a contrast is to identify a weighted combination of events using a character string specifier. The general syntax is:

	(+/-)NxEVENT [ | (+/-)NxEVENT... ]

where EVENT is the name of an event and N is a positive (+) or negative (-) weight applied to the event. Multiple events are included by separating entries with a vertical bar. For example, the [1] listen event shown in the previous section could equivalently be specified as '+1xLISTEN'using an event string specifier. The [1 -1] "listen>ignore" contrast would be specified as '+1xLISTEN|-1xIGNORE'. aa will scan the design matrix for each of the named events and apply the specified weight, with(nuisance regressors being zero-weighted. You may find use of an event string specifier to be more convenient than the other available options for contrast definition.

FYI: Event names must be UPPERCASE to use an event string specifier. If using BIDS input, be sure to set the aap.acq_details.convertBIDSEventsToUppercase flag.

**Miscellaneous Contrast Programming Issues**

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


### Second level modeling

For second-level modeling, include the following modules in your tasklist:

    <module><name>aamod_secondlevel_model</name></module>
    <module><name>aamod_secondlevel_contrasts</name></module>
    <module><name>aamod_secondlevel_model</name></module>

These must come after the modules defining the first level modeling.

In a second-level model, aa automatically generates a "T > 0" activation map, a "T < 0" deactivation map, and an F map ("T <> 0") for each contrast defined at the first level. Images of the three maps are saved at the top level of aamod_secondlevel_threshold_XXXXX as:

    diagnostic_CNAME_Group_Mean_Activation_VIEW.jpg
    diagnostic_CNAME_Group_Mean_Deactivation_VIEW.jpg
    diagnostic_CNAME_Group_Mean_VIEW.jpg

where CNAME is the contrast name and VIEW is overlay_0, overlay_1, or overlay_2 for collections of axial, sagittal, coronal, or axial sections, and render for the standard SPM six-view surface render. The map data are written to the named contrast directory under group_stats. The thresholded maps are saved as thrF_0001.nii, thrT_0002.nii, and thrT_0003.nii. The corresponding unthresholded maps (copied or linked from aamod_secondlevel_contrast) are spmF_0001.nii, spmT_0002.nii, and spmT_0003.nii.


For additional information on modeling, see the [Tutorial Introduction link]([Tutorial](https://github.com/automaticanalysis/automaticanalysis/wiki/Tutorial) 
) in the sidebar.
