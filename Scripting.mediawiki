= Scripting = 
== Style guide for writing modules ==
=== Compulsory ===
You must follow these rules
* In version 4, you should always get inputs using either ''aas_getinputs_bystream'' or ''aas_getimages_bystream'' (for epis). You may, in exceptional circumstances, use file filtering on particular directories, but this should be very general, so that no matter what processing stages have been run previously (e.g., smoothing, or normalization) the script will pick up the right files.
* Within modules, you should always access settings with
 aap.tasklist.currenttask.settings.[settingname]
rather than
 aap.tasksettings.(modulename).[settingname]  <<NOT THIS
for two reasons. Most importantly, if there is more than one instance of (modulename) in a tasklist, you won't know which one holds the settings for the current job. Second, aap.tasklist.currenttask can be customised by extraparameters in the tasklist.

* To loop over sessions, use
 for sess=aap.acq_details.selected_sessions
rather than
 for sess=1:length(aap.acq_details.sessions) <<NOT THIS
as the user may select a subset of sessions to be executed for a given branch.
Also, to find the first session, do
 if (sess==aap.acq_details.selected_sessions(1))
   ...
rather than
 if (sess==1) <<NOT THIS
   ...
for the same reason

=== Optional ===
* In XML module headers it is more convenient to use
<syntaxhighlight lang="xml">
<aap>
  <tasklist>
    <currenttask>
      ...
    </currenttask>
  </tasklist>
</aap>
</syntaxhighlight>

rather than 
<syntaxhighlight lang="xml">
<!-- NOT THIS-->
<aap>
  <tasksettings>
    <aamod_[modulename]>
      ..
    </aamod_[modulename]>
  </tasksettings>
<aap>
</syntaxhighlight>

Both syntaxes work, but it is easier to change the name of a module in the former syntax because only the .xml filename must be changed, and not the .xml code itself.

== Matlab code for aa ==
For aa version 3, you can look at this [http://www.cambridgeneuroimaging.com/autoDoc summary of the Matlab functions underlying aa]

== XML code underlying recipes (aa version 4) ==
The code for an example recipe, from ''aap_tasklist_typical_fmri.xml'' is shown below. Items can be added to the end of any recipe in your user script with the aas_addtask command, or you may copy and modify the .xml tasklist to fit your particular analysis.

<syntaxhighlight lang="xml">
<?xml version="1.0" encoding="utf-8"?>
<aap>
    <tasklist>
        <initialisation>
            <module><name>aamod_checkparameters</name></module>
            <module><name>aamod_evaluatesubjectnames</name></module>
            <module><name>aamod_study_init</name></module>
            <module><name>aamod_newsubj_init</name></module>
        </initialisation>
        <main>
            <module><name>aamod_autoidentifyseries_timtrio</name></module>
            <module><name>aamod_get_dicom_structural</name></module>
            <module><name>aamod_get_dicom_epi</name></module>
            <module><name>aamod_converttmaps</name></module>
            <module><name>aamod_copystructural</name></module>
            <module><name>aamod_convert_epis</name></module>
            <module><name>aamod_realign</name></module>
            <module><name>aamod_tsdiffana</name></module>
            <module><name>aamod_slicetiming</name></module>
            <module><name>aamod_coreg_noss</name></module>
            <module><name>aamod_norm_noss</name></module>
            <module><name>aamod_norm_write</name></module>
            <module><name>aamod_smooth</name></module>
        </main>
    </tasklist>
</aap>
</syntaxhighlight>


You can easily modify the Recipe you are using by making a copy of the tasklist and changing it according to your needs, by deleting modules and adding modules of your own. It's as simple as adding some code like this to the recipe between the ''<main>'' and ''</main>'' sections. For instance:

<syntaxhighlight lang="xml">
<module><name>aamod_samplemodule</name></module>
</syntaxhighlight>

In aa version 4, reordering modules is a simple as reordering the lines in the tasklist. aa will then reconnect the data flow from one module to the next. It is a good idea to check the dependencies displayed by aa when you run your user script, to check the data flow is as you had planned.

''tobecompleted'' and ''epiprefix'' are no longer used - data flow is determined by the "inputstreams" and "outputstreams" in each modules .xml settings

=== Default parameters ===

You may wish to customise general aa and spm settings - for a full list of these look in the [[Manual_Reference | Command Reference]] 
An example parameter set is shown below. Descriptions of the parameter sets can be found in the [[Manual#Modify parameter set selection | Manual]]:

== How to update modules from aa version 3 to aa version 4 ==
Each of these changes is quite quick and simple to do.
=== (1) Design ===
Identify the inputs and outputs of your module. Some of these are likely to correspond to existing stream types, others (typically the outputs) will be new stream types - take a look at the [[Stream_Reference]].
=== (2) Modify your .xml module ===
Add the <inputstreams> and <outputstreams> sections to your module. Why not [http://imaging.mrc-cbu.cam.ac.uk/svn/aa/versions/release-4.0-beta/aa_modules/aamod_norm_write.xml copy an example]?
=== (3) Change the way your module finds its input files ===
Use the ''aas_getfiles_bystream'' or ''aas_getimages_bystream command''. Don't filter directly for files any more - this is bad style, as it restricts interoperability with inputs from other sources that may have different filenames. This generally makes your code simpler and tidier. For example:
 imfn=aas_getimages_bystream(aap,subjnum,sessnum,'epi');

=== (4) Make sure your module describes it outputs ===
Any outputs from the module will ''only'' be able to be used if they can be read in as a stream by a subsequent module. You must use the aas_desc_outputs command to describe them. Some examples are:
 aap=aas_desc_outputs(aap,subjnum,'normalisation_seg_sn',subj.matname);
 aap=aas_desc_outputs(aap,subjnum,sessnum, 'epi',epioutputfiles); 
A subject-level module can write outputs at an level; a subject-level module can write subject or session outputs; and a session-level module can only write out at the session level.

== Univariate modelling and contrasts in aa version 4 ==
[[Modelling_and_Contrasts|There is a new method for specifying models and contrasts in aa version 4, which has its own page.]]

== Univariate modelling and contrasts in aa version 3 ==

See [[Aaver3_Modelling_and_Contrasts | this for aa version 3 modelling]]

=== Second Level Model ===

The Second Level Model calculates the second level model and contrasts for your entire study, allowing you to judge group activations. This module is essentially self-sufficient and does not usually need any modification to function, although if you are an advanced user, you might want to dig in deeper.

=== XML customisation ===

Each module requires an XML script to go with it, let's take the example of a module called ''aamod_firslevel_model.m' and its xml file ''aamod_firstlevel_model.xml'':

 <?xml version="1.0" encoding="utf-8"?>
 <aap>
   <tasksettings>
    <aamod_firstlevel_model domain='subject' desc='First level model' modality='MRI'>
      <firstlevelmasking>1</firstlevelmasking>
      <includemovementpars>1</includemovementpars>
    </aamod_firstlevel_model>
   </tasksettings>
 </aap>

Importantly, its name must be identical to the name of your module (e.g. ''aamod_firstlevel_model''). It calso contains information on the domain of the module (session/subject/study) and the modality (MRI/EEG/MEG) and also contains a number of default parameters within itself, in this case, ''firslevelmasking'' and ''includemovementpars''. You can change all these values within the XML according to your needs.

=== Including modules in the User Script ===

In order to include these three extra modules, add the following tasks to the bottom of [[Manual#Setting specific parameters distinct from defaults|section 6]] of your [[Manual#User_Script|user script]]:

 analysisname='chromatic';
 myextraparams.stats_suffix=analysisname;
 aap=aas_addtask(aap,['aamod_firstlevel_model_' analysisname],'swar','[previous]',myextraparams);
 aap=aas_addtask(aap,['aamod_firstlevel_contrasts_' analysisname],[],'[previous]',myextraparams);
 aap=aas_addtask(aap,['aamod_secondlevel_model_' analysisname] ,[],'[previous]',myextraparams);

Here we choose to name the analysis ''chromatic'', and we make it call aamod_firstlevel_model_chromatic, etc. Therefore, make sure both your .m and .xml files are called appropriately, and that the name within the xml file is [[#XML Sustomisation|set correctly]]. Happy modelling!
