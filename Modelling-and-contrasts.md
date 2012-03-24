aa version 4 has a new method for the efficient specification of models and contrasts, which reduces or eliminates the need for Matlab programming.

To analyse fMRI data, a multiple regression model is typically set up for each subject, which tries to explain the pattern of BOLD activity at each voxel by a combination of modelled hemodynamic responses (e.g., to the stimuli, responses, or particular cognitive demands). Specifying the model involves specifying the onset and duration of each of the occurrences of the events you wish to model. 
 
Two aa modules, '''aamod_firstlevel_model.m''' and '''aamod_firstlevel_contrasts.m''' are used.  In aa version 3, it was necessary to customise these, but this is usually no longer necessary, as all the description of the model is now separated into the task settings for the modules. 

= First level modelling =
The first thing you need to do is choose a tasklist that contains modelling. For example, [http://imaging.mrc-cbu.cam.ac.uk/svn/aa/versions/release-4.0-beta/aa_recipes_and_parametersets/aap_tasklist_fmri_noslicetiming_cbu32channel_withmodel.xml this tasklist] includes the lines
```xml
            <!-- Modelling. Now no need to make local copies of first or second level .m files -->            
            <module><name>aamod_firstlevel_model</name></module>
            <module><name>aamod_firstlevel_contrasts</name></module>
            <module><name>aamod_secondlevel_model</name></module>
```
You may also add these modules to a tasklist that doesn't have them using the aas_addtask command in your user script.

As with all other task settings for modules, you may change them in one of three ways, which we go through in turn.

== With Matlab in your user script ==
You may set up the model details using Matlab code in your user script. You can specify a single model which applies to all subjects and sessions, or be more specific, with multiple models. aa first checks for a subject & session specific model, then one with a wildcard in subject or session, the one with a wildcard in both. This means that if all but one of your subjects are the same, you may use a wildcard, then override for the single subject that is different.

To add a single type of event, in your user script, add lines like

```matlab
aap=aas_addevent(aap,modulename,subject,session,eventname,ons,dur,parametric);
```
 where
  modulename=name of module (e.g.,'aamod_firstlevel_model') for which this event applies
  subject=subject for whom this model applies
  session=session for which this applies
  eventname=name of the stimulus or response event
  ons=event onset times (in scans). Does not need to be sorted
  dur=event durations (in scans), either a single element (if all occurrences have the same duration) or in order that corresponds to ons 
  parametric=parametric modulator (optional - can omit)

=== Examples ===
```matlab
aap=aas_addevent(aap,'aamod_firstlevel_model','*','*','VisualStimulus',[0:15:75],7.5);
aap=aas_addevent(aap,'aamod_firstlevel_model','*','*','AuditoryStimulus',[0:4:75],0);

ons=[0:15:75];
dur=7.5;
aap=aas_addevent(aap,'aamod_firstlevel_model','CBU110011','avtask','AuditoryStimulus',ons,dur,parametric);
```
== Modifying XML directly ==
You may also specify the design by modifying the .xml in the aamod_firstlevel_model.xml directly. As a simple example:
```xml
     <model>
        <subject>*</subject>
        <session>*</session>
        <event>
            <name>VisualStimulus</name>
            <ons>0 15 30 45</ons>
            <dur>7.5</dur>
        </event>
        <event>
            <name>Response</name>
            <ons>5 6 8 12 44</ons>
            <dur>0</dur>
        </event>
    </model>
```
The wildcard "*" for subject & session mean that this model applies to every subject & session. 

This describes a block design, with a visual stimulus every 15 scans each of which lasts 7.5 scans. This is punctuated by occasional responses, which are modelled as an instantaneous event. The onsets of the events, and their durations, are specified in units of "scans". Where the duration of every event is the same, a single number may be specified. Where it varies from event to event, you can provide a vector of durations. For example:
```xml
            <ons>0 15 30 45</ons>
            <dur>6 7 5 7</dur>
```

Sometimes the events are the same in every subject, and so a single model can be used in all subjects. However, if stimuli are randomised or counterbalanced, or if you are modelling responses, these are likely to be different for each person. If the model differs from person to person, you may provide many of these "model" blocks with different "subject" fields. The subject fields must match the name used for the subject directory, and the session must be the same as in the aas_addsession command in your user script. For example:
```xml
<model>
        <subject>CBU110011</subject>
        <session>visualtask</session>
        <event>
            <name>VisualStimulus</name>
            <ons>0 15 30 45</ons>
            <dur>7.5</dur>
        </event>
        <event>
            <name>Response</name>
            <ons>5 6 8 12 44</ons>
            <dur>0</dur>
        </event>
    </model>
    <model>
        <subject>CBU110012</subject>
        <session>visualtask</session>
        <event>
            <name>VisualStimulus</name>
            <ons>0 15 30 45</ons>
            <dur>7.5</dur>
        </event>
        <event>
            <name>Response</name>
            <ons>1 6 8 29</ons>
            <dur>0</dur>
        </event>
    </model>
```
Where both a wildcard and more specific model are provided for a given subject, the more specific one is used. The order of checking is: (1) subject & session specified; (2) either subject or session specified, and a wildcard for the other; (3) wildcards for both subject & session. This way, if you have mostly used the same design, but one subject isn't the same, you can just override the definitions for this one subject.

== Modifying settings in the tasklist ==
If the settings change in the course of your tasklist, for example in a branched analysis, you may want to change the settings in your tasklist by adding an "<extraparameters>" section to the module in question. An example (for smoothing, not modelling) is [http://imaging.mrc-cbu.cam.ac.uk/svn/aa/versions/release-4.0-beta/aa_recipes_and_parametersets/aap_tasklist_branching_example3.xml here].

= First Level Contrasts =
== With Matlab in your user script ==
To make things easier and less error prone, you may specify contrasts in a number of different formats, depending on whether you plan to apply the same contrast vector to every session (typical for repeated blocks of the same design), just contrast a single session, or apply a more complex contrast that differs from session to session.

To your user script, add one or more lines with this syntax
```matlab
aas_addcontrast(aap,modulename,subject,format,vector,contype,automatic_movesandmeans)
```
 where...
  modulename=name of module (e.g.,'aamod_firstlevel_contrasts') for which this contrast applies
  subject=subject for whom this model applies
  format=format for contrast specification, one of: 
   * "sameforallsessions" - vector contains contrast to be applied to all sessions 
   * "singlesession:[sessionname]" - vector contains contrast for just one session,
     all other sessions will be set to 0. [sessionname] should be replaced with name of that session.
   * "uniquebysession" - long contrast string that separately specifies contrast for every session
  contype="T" or "F" (defaults to "T")
  automatic_movesandmeans=1 or 0, add means & moves to contrast automatically?

=== Examples ===
```matlab
aap=aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','singlesession:avtask',[0 0 1 1 1])
aap=aas_addcontrast(aap,'aamod_firstlevel_contrasts','*','singlesession:avtask',[0 0 1 1 1],'stimulus-fixation','T')
```
== Modifying XML directly ==
Make your own copy of aamod_firstlevel_contrasts.xml, typically in the same directory as your user script. You might want to use:
```matlab
>> copyfile(which('aamod_firstlevel_contrasts.xml'),'.')
```
The contrasts are then specified with sections like this:

```xml
    <contrasts>
        <con>
            <format>singlesession</format>
            <session>avtask</session>
            <vector>1 -1</vector>
        </con>
    </contrasts>
```
In this simple example, the contrast refers to one session only (all others are given zero weight in the contrast). There are two regressors for this session, and they're weighted with [1 -1] respectively. You don't need to specify the zeros for the movement parameters or session means -  these are added automatically.

If you have a number of blocks of a similar design, and wish to apply the same contrast to every block, the syntax is similar:
```xml
    <contrasts>
        <con>
            <format>sameforallsessions</format>
            <vector>1 -1</vector>
        </con>
    </contrasts>
```

== Modifying settings in the tasklist ==
As for modelling, if the settings change in the course of your tasklist, for example in a branched analysis, you may want to change the settings in your tasklist by adding an "<extraparameters>" section to the <module> element in question. An example (for smoothing, not contrasts) is [http://imaging.mrc-cbu.cam.ac.uk/svn/aa/versions/release-4.0-beta/aa_recipes_and_parametersets/aap_tasklist_branching_example3.xml here].
