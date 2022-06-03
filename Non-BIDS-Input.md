The use of BIDS greatly simplifies file input. However, eventually you may need to work with data that has not been BIDS converted, such as data obtained directly from a scanner. We review here how to input NifTi and DICOM files directly in aa.

### Direct NifTi Input

BIDS data is NifTi data, albeit having a standardized organization to assist processing. As such, the coding for direct NifTi input in aa shares many similarities with BIDS input. The same modules are used (e.g., aamod_structuralfromnifti for structural data and aamod_epifromnifti for functional data). The main difference is instead of calling aas_processBIDS, file information must be explicitly specified in the userscript. This is done using the aa utility functions aas_addsubject and aas_addsession. However, there are a few lingering coding quirks because of the implicit BIDS influence.

The general calling convention of aas_addsubject is as follows:

 	aap = aas_addsubject(aap, subjectID, directory_name, data_type, { path-to-data } ...)

The ellipsis here indicate that additional data_type and { path-to-data } pairs may appear (discussed below).

FYI: The function name is somewhat confusing because it can be called multiple times for a given subject. Think of it as aas_addDataForsubject.

Per the usual aa convention, the first parameter passed is the aap structure (which is then modified and returned). The subjectID is a label you will use to refer to the subject elsewhere in the userscript (e.g., aas_addevent and aas_addcontrast). Additionally, aa uses these to refer to the subject in results files and figure labels. Any label may be used, but short alphanumeric strings are recommended (see FAQ: What are some Good aa Data and Programming Practices?). Next, the top level directory name for the subject's data is passed as directory_name. (This might be the same as the subjectID, depending on how you named your data directories). That is, if the subject data is organized as follows:

    sub01
        T1.nii
        functional01.nii
        functional02.nii ...

Then you would pass a full path for the directory sub01 as the directory_name for subject 01:

    aap = aas_addsubject(aap, 'sub01', 'sub01' ...

However, aa will accommodate any directory naming scheme. For example:

    SEPT012020_123_456
        T1.nii
        functional01.nii
        functional02.nii ...

    aap = aas_addsubject(aap,'sub01','SEPT012020_123_456' ...

The feature allows you to assign a convenient subject name independent of the directory naming. 

FYI: aa provides several options for how directory naming is handled in aas_addsubject. These options are selected using the directory_conventions parameter subject_directory_format. Specifying a value of 3 selects explicit naming as done in the example above and is the default. Other options include deriving subject names automatically from the directory name or providing subject names in an auxiliary cell array. See comments at the top of aas_addsubject.m for more information.

The remaining parameters passed to aas_addsubject are one or more data identifier-pathname pairs. The data identifier is one of structural, functional, diffusion, fieldmaps, or specialseries and the identifier-pathname is cell array containing one or more full pathnames to the file.

For example, this code snippet specifies one structural and two functional (epi) files:

	sfile  = '/path/to/data/SEPT012020_123_456/T1w.nii';
	ffiles = { '/path/to/data/SEPT012020_123_456/session01.nii'...
				  '/path/to/data/SEPT012020_123_456/session02.nii' };

	aap = aas_addsubject(aap,’S01’,’sub01’,'structural',{sfile},'functional',{ffiles});
            
Note the use of the ‘structural’ and ‘functional’ keywords, and that the paths are passed as a cell array. (In this example, the ellipsis is Matlab syntax used to indicate statement continuation.) Analogous syntax is used for specifying diffusion and other file types.

FYI: You must call aas_addsubject at least once for each subject in your data. You may call aas_addsubject multiple times for a given subject, adding, say, the structural and functional data in separate calls. 

_aas_addinitialstream_

An alternative option for NifTi is to input the data as initial streams using the aa utility aas_addinitialstream:

	aap = aas_addinitialstream(aap,streamname,subjectID,[sessionID],'path/to/file');

For example:

	aap.directory_conventions.subject_directory_format = 1;
	aap = aas_addsubject(aap,'S1157');
	sfile = '/path/to/data/SEPT012020_123_456/T1w.nii';
	aap = aas_addinitialstream(aap,'structural','S1157', sfile);

Note aamod_structuralfromnifti and aamod_epifromnifti do NOT appear in the tasklist when using this approach

_aas_addsession_

To complete specification of functional data, you must explicitly define sessions. This is done using the addsession function. The general syntax is as follows:

	aap = aas_addsession(aap,session-name);

The session name is arbitrary -- this is simply a label aa uses to refer to a given session in other utilities and analysis results. You will probably use names that are meaningful to the analysis (e.g. "famous_faces"). Short alphanumeric labels are recommended. aa associates the names you create in addsession to the session data in the order they are listed in addsubject. There must be one call to aas_addsession for each functional series entry appearing in aas_addsubject. If these don’t match, aa will halt later in the analysis with an mysterious index exceeds array bounds message. The session IDs need not be identical for each subject, but there must be the same number defined for each subject (e.g., you can't define four sessions for one subject and three for another).

We specified two sessions in addsubject in the code example above, so we must define two sessions using addsession:

	aap = aas_addsession(aap,'SESS01');
	aap = aas_addsession(aap,'SESS02');

Calls to aas_addsession may appear before or after aas_addsubject in the tasklist. You can find example scripts with either ordering.

_NifTi Header Information_

A difficulty of direct NifTi input is that critical imaging parameters (e.g., TR) must be provided explicitly because this information does not exist in the files. There are several options for doing so. Some modules take the information as a parameter. However, a general option is to pass an auxillary file containing this information in the call to addsubject. This information is typically provided as a JSON file. Alternately, it may be supplied as a DICOM “dcmhrd” header (see the Matlab documentation on dicominfo for more information on the dcmhdr file format). Note that although a DICOM header contains an enormous number of fields, only TR, TE, slicetimes, sliceorder, and echospacing are used by modules in the aa distribution (as of this writing).

The header information is combined with the epi file as a Matlab structure having the fields hdr and fname. Here is how you would include a JSON header for the epi file in the previous code example:

	sfile = '/path/to/data/SEPT012020_123_456/sub01_T1w.nii';

	fname = '/path/to/data/SEPT012020_123_456/sub01_task.nii';
	hname = '/path/to/data/SEPT012020_123_456/sub01_task.json';
	wrapper = struct('fname', fname, 'hdr', hname);

	aap = aas_addsubject(aap, ’S01’, ‘S01’ 'structural', {sfile}, 'functional', {wrapper});

Note the structural filename and the epi "wrapper" structure are passed as a cell array (even though in this example each contains only a single entry). Typically you would include several epi files, each paired with an entry in an array of structures.

### Direct DICOM Input

Userscript coding for DICOM input is similar to that used above for NifTi. There are two notable changes:

	1) series numbers are passed to aas_addsubject rather than pathnames
	2) the scanner used to collect the data must be identified

Additionally, minor changes are required in the tasklist. We review these in turn.

_Tasklist for DICOM Input_

A different set of modules are used for DICOM input than those used for NifTi or BIDS. The following snippet is typical of processing DICOM structural and functional data:

	<module><name>aamod_autoidentifyseries_timtrio</name></module> 
			
	<module><name>aamod_get_dicom_structural</name></module>
	<module><name>aamod_convert_structural</name></module>

	<module><name>aamod_get_dicom_epi</name></module>
	<module><name>aamod_convert_epis</name></module>   
  
	[ remainder of tasklist goes here ]

A DICOM file includes header information that aa requires to read the data. However, DICOM files from different scanner manufacturers have a different header layout. As such, the first task when using DICOM input is to identify the scanner used to collect the data (aa refers to this as autoidentification for reasons described later). As of this writing, autoidentify modules are available for the Siemens timtrio, generic Siemens, Philips, and General Electric scanners -- see aamod_autoidentify_* in the modules directory. In this example, we assume a Siemens timtrio scanner. 

Processing of structural input uses aamod_get_dicom_structural followed by aamod_convert_structural, with analogous modules appearing for the functional data. These read the DICOM data and convert it to NifTi. The remainder of the tasklist is identical whether using DICOM, NifTi, or BIDS input.

FYI: Modules are provided for structural, t2, epi, diffusion, fieldmap, and special series DICOM input. See the files aamod_get_dicom_XXX.m/xml and aamod_convert_XXX.m/xml in the code distribution.

_Using aas_addsubject with DICOM files_

DICOM data is identified by a series number. This is an index used in the directory name and is passed to aas_addsubject instead of a pathname. For example, we assign the structural file for a subject using:

	aap = aas_addsubject(aap, 'sub23', 'sub23_123ABC', 'structural', 7);

This assumes the DICOM structural files for sub23 are located in the directory:

	[aap.directory_conventions.rawdatadir]/sub23_123ABC/scans/7

For convenience, we define a simple subject label ('sub23') that omits the directory name suffix.

FYI: Some scanners append a protocol label to the series number when naming data directories (e.g., .../7-T1W instead of .../7). The protocol label should be deleted from the directory names, either manually or using a simple shell script.

Functional data is specified in a similar fashion. Series numbers for multiple sessions are passed as a vector:

	aap = aas_addsubject(aap,'sub23','sub23_123ABC','functional',[12 14]);

This assumes functional data for sub23 is located in the directories:

	[aap.directory_conventions.rawdatadir]/sub23_123ABC/scans/12
	[aap.directory_conventions.rawdatadir]/sub23_123ABC/scans/14

Finally, you must explictly define sessions for the functional DICOM data. The example above included two functional sessions, so two calls to aas_addsession are required:

	aap = aas_addsession(aap,'SESS01');
	aap = aas_addsession(aap,'SESS02');

All subjects must have the same number of sessions.

### DICOM input with autoidentification

aa can identify some types of DICOM files if supplied with the DICOM protocol name used to acquire the data. The T1, T2, and/or fieldmap scans used in your analysis can be identified using DICOM header (this option is currently not implemented for functional or diffusion data). When using autoidentification of a given file type, a call to aas_addsubject for that data is omitted.

Four aap field settings are required:

	aap.options.autoidentifystructural = 1;
	aap.directory_conventions.protocol_structural = 'T1w_MPR';
	aap.options.autoidentifystructural_choosefirst = 1;
	aap.options.autoidentifystructural_chooselast = 0;

The first entry specifies autoidentification should be used for the structural (T1) data. A protocol string is then specified in the protocol_structural field. The protocol can be found by examining the file header or (more commonly) simply provided by the experimenter. Make sure capitalization and whitespace is correct when specifying the protocol name. It must exactly match the protocol name appearing in the DICOM header.

More than one structural scan may have been collected for a given subject in your data. When using autoidentification, aa will pick either the first or the last structural image it finds, according to the choosefirst or chooselast flags. If both flags are set, choosefirst takes precedence. (Alternative, you can select any structural scan by passing its series number to addsubject, as shown in the previous section. However, reverting to use of a series number rather defeats the purpose of using autoidentification.)

FYI: Use of the choosefirst and chooselast flags are not restricted to DICOM input. Rather, they are required when using any data that includes multiple structural files, including BIDS input.

Autoidentification is also available for T2 data. The relevant aap fields are shown in the following example:

	aap.options.autoidentifyt2 = 1;
	aap.directory_conventions.protocol_t2 = 'T2w_SPC';
	aap.options.autoidentifyt2_choosefirst = 1;
	aap.options.autoidentifyt2_chooselast = 0;

Here, it is assumed T2w_SPC is the protocol used for T2 acquisition.

For fieldmaps, only the number of fieldmaps are required:

	aap.options.autoidentifyfieldmaps = 1;
	aap.options.fieldmaps_number = 2;

Finally, autoidentfy is not currently available for functional data. As such, you will specify functional data using aas_addsubject and series numbers as shown in the previous section.

FYI: The DICOM data saved by some scanners may use directory naming that interferes with autoidentification. A known issue is the use of "resources" as a subdirectory name by Siemens scanners (the Matlab file utilities will not search a directory named "resources"). This is most easily corrected using a shell script that renames such subdirectories to something unobjectionable (e.g., "dicom_files").  

### Summary

As you can see, reading DICOM or NifTi files in aa is rather complex. You may find it easier to convert your data to BIDS rather than coding direct input. There are a number of freely-available BIDS conversion utilities available to do so.