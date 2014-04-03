## How?
Put aas_connectAApipelines(...) in your user script, after you have added your subjects and sessions.  Examples are shown below.

## Why?
Connecting pipelines is similar to creating a [branched tasklist](https://github.com/rhodricusack/automaticanalysis/wiki/Branched-tasklists), such that you can direct AA streams from a common pipeline (e.g., common preprocessing stages), to multiple different analyses.  However, this method is more flexible, and offers a few unique advantages:

* The **local** pipeline (i.e., the new one) can live in a different location than the **remote** pipeline (i.e., the one that has already been run).  They can be in different folders/drives on the same computer, or even on different machines that are accessible via [SSH](http://cusacklabcomputing.blogspot.ca/2012/03/quicker-ssh-config-files-and-automatic.html).  This feature can be used, for example, to easily and seamlessly connect preprocessed data from central repository to any number of individual analyses on remote machines, without having to manually copy and import data.  Therefore, local pipelines are automatically aware if the remote data streams have changed, and will re-run any stages that depend on those data.  Also, local pipelines can never cause earlier stages in the remote pipeline to be re-run (there are rare cases where this can happen if all the modules are in a single pipeline).

* Local pipelines can connect to multiple remote pipelines; this allows you to collect data streams from multiple different locations and analyses into a single new analysis.  For example, I might want to take new segmentation data from one location (e.g., an analysis on Rhodri's computer), apply the normalization parameters to preprocessed EPI data from the central storage, and run it on my local machine.  One caveat (for now!) is that each of the unique remote pipelines must contain all the subjects and sessions that you wish to process in the local pipeline. 

* Local pipelines can select a **subset** of subjects and sessions.  This should be self-explanatory... we often wish to run an analysis on only some subjects, or on some runs of data, without having to copy and import individual data streams.

## Usage
`aap = aas_connectAApipelines(aap, remoteAAlocations);`

remoteAAlocations : a struct array with the following fields:

'host': The IP address of the remote machine. Leave this as an empty string '' if the remote location is on the local machine.  SSH keys must be set up in advance to use this feature (see the WIKI).

'directory': The full path to remote the AA pipeline. In that folder there should be file called aap_parameters.mat that contains all the AA information about the remote analysis.

'allowcache': If set to 1, streams from the remote location will be cached on the local machine (in ~/aaworker/). Useful for preventing excessive network activity if you are connecting to remote machines. If set to 0, disables caching. Should probably be set to 0 if your remote AAPs live on the same local machine. If set to -1, will use caching behaviour determing by aap.directory_conventions.allowremotecache.

'maxstagetag': By default, we take data streams from the remote AAP `from the *last* stage at which they are outputs. However, if you want to take stream outputs from an earlier stage, specify the full stage tag here.  Leave as an empty string '' for default behaviour, or give a string (e.g., 'aamod_realign_00001').  Also can used to select streams from a particular branch of the remote AA.

'checkMD5': if set to 1, we check the status of data streams at the remote location *before* the AA engine runs. If the remote data differs from the local data (determined by comparing MD5s), then we force the stages that use that remote data to re-run.  Normal behaviour (i.e., if checkMD5 is 0), is that streams are only compared right before a module is run; if that stage is already done, then we would never look at the status of the remote data.

remoteAAlocations is struct array, because we can specify multiple remote locations.  Priority is given to earlier array elements, so if a data stream is found at multiple remote locations, we take that stream from the location that occurs first in the array.

## Examples

Configuration of aas_connectAApipelines() is done entirely in your user script.  Selecting subsets of subjects and sessions is accomplished by specifying these as you would normally; only those subjects and sessions listed in the local AA are transferred from the remote location.
```
% Automatic analysis - User master script
% Example 1 for connecting AA pipelines:
%    Perform a connectivity analysis on one subject's data (two sessions),
%    taken from /imaging/annika03/ped_coil_test/.  In that location,
%    there are multiple subjects with 4 sessions of data each.

% This is the local tasklist; it starts with aamod_smooth, and will grab the 'epi'
% stream from the remote location.
aap = aarecipe('aap_tasklist_seedConnectivity_pilot3T_GLMD.xml');
aap = aas_localconfig(aap);

% Where to put the analyzed data (i.e., the local pipeline)
aap.acq_details.root = '/imaging/conor/Resting_fMRI/';
aap.directory_conventions.analysisid = '3T_seedConnectivity_AL_pedcoil';

% Where is the raw data?  Probably don't need to specify this...
aap.directory_conventions.rawdatadir = '/imaging/annika03/ped_coil_test/rawdata';

% Miscellaneous options, note that I'm globally disabling the remote cache.
aap.directory_conventions.rawdataafterconversionprefix = 'r';
aap.directory_conventions.allowremotecache = 0;
aap.directory_conventions.ROIdir = '/imaging/conor/ROIs';

% Miscellaneous task options
aap.tasksettings.aamod_smooth.FWHM = 10;
aap.tasksettings.aamod_unnormalise_rois.ROIlist = 'L_Heschel_roi.nii';
aap.tasksettings.aamod_GLMdenoise_noEPI.GDmode = 'SPMdesign';

% The Sessions: these *must* be the names of sessions in the remote location.
% Here, I specify only two of the four sessions that are present in the remote location.  
aap = aas_addsession(aap,'lullabies_1');
aap = aas_addsession(aap,'lullabies_2');

% The Subjects: these *must* be the same names of subject in the remote location.
% The third argument (session numbers - [0 0]), isn't used because sessions are grabbed by their name.
% Like the sessions (above), I am listing only one of many subjects present at the remote location.
aap = aas_addsubject(aap, 'pedTest_100713', [0 0]);
aap = buildSubjectModel(aap, [98 98], [1 2], 0, 0, 0, {'aamod_firstlevel*' 'aamod_GLM*'});

% Create the remoteAAlocations structure.  In this example, there is only one remote location.
% In the remote location, there are two branches: normalised (1st branch) and and non-normalised
% 2nd % branch).  By default, aas_connectAApipelines would grab the epi stream from the *last* 
% stage at which epi is an output (i.e., somewhere in the second, non-normalised, branch).  I want
% the normalised data, so I use 'maxstagetag' to tell aas_connectAApipelines where to look.
remotePipes = struct('host',           '', ...
                     'directory',      '/imaging/annika03/ped_coil_test/data/pedCoil/', ...
                     'allowcache',     0, ...
                     'maxstagetag',   'aamod_norm_noss_00001', ...
                     'checkMD5',       1);

% Connect this analysis to Annika's pipeline
aap = aas_connectAApipelines(aap, remotePipes);

aap = aa_doprocessing(aap);

aas_garbagecollection(aap, true);
```