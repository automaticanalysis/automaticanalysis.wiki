## Pipeline Specification

Regardless of the analysis type (task-based, resting state, VBM) or imaging modality (fMRI, eeg, meg), specification of an analysis pipeline in aa requires two files: a **tasklist** and a **userscript**. The tasklist is an XML specification of the processing steps to apply, and the userscript provides parameter customization and execution control.

This reference page demonstrates a minimal sample pipeline specification. See the documentation tutorial and the example directory in the code repository for more complete examples.

### The taskist

The tasklist is an XML specification of the pipeline. The entries are selected from a collection of aa modules, each of which implements a specific processing task. There are currently over 200 modules offered by aa -- a list is provided in the sidebar links. 

### The userscript

The userscript is a Matlab mfile. The userscript can contain any valid Matlab code, but some custom functionality is required to interact with aa. This takes the form of setting fields in a Matlab struct (called aap by convention), either directly or using one of the aa provided utiiity functions. Once the parameter structure is complete, it is passed to the aa scheduler when will then run the analysis.

### aa Modules

Each module is defined by 1) an mfile that contains the code and 2) an xml header that defines inputs, outputs, and settable parameters for the module. Occasionally you may redefine a module input or output (see FAQ: How (and why) do I rename a stream). However, more common is setting module parameters. This can be done either in the userscript or tasklist (see FAQ How do I change a module parameter?).


**Example**

The listings below show an example tasklist and userscript:

TASKLIST

    <?xml version="1.0" encoding="utf-8"?>
    <aap>
    <tasklist>
        
        <initialisation>	
            <module><name>aamod_study_init</name></module>
        </initialisation>
		
        <main>
         
        <module><name>aamod_structuralfromnifti</name></module>
        <module><name>aamod_epifromnifti</name></module>
        <module><name>aamod_realign</name></module>  
        <module><name>aamod_coreg_extended</name></module>
        <module><name>aamod_segment8_multichan</name></module>
        <module><name>aamod_norm_write_epi</name></module>   
    
        </main>

    </tasklist> 
    </aap>


USERSCRIPT

	aa_ver5;
	aap = aarecipe('/path/to/tasklist');
	aap.directory_conventions.root = '/path/to/bigdisk';
	aap.directory_conventions.analysisid = 'basic';
	aap.directory_conventions.rawdatadir = '/path/to/toplevel/BIDS';
	aap = aas_processBIDS();
	aa_doprocessing(aap);

As shown, the script begins by initializing the aa (version 5) engine by calling `aa_ver5`, then the aap struct is initialized. Parameter customization follows, which includes specification of a root directory, a directory under root where aa will write analysis results, and a full pathname to the location of the data (unspecified parameters use the default value defined in the aa parameter file). The code then reads the data (a BIDS dataset is assumed here for simplicity) and finally passes the completed aap struct to `aa_doprocessing` to begin the analysis.

You run the analysis by executing the userscript from within Matlab.

Although this example is somewhat atypical -- you generally specify more analysis options as well as a statistical model -- it is a proper and complete specification of a fMRI preprocessing pipeline in aa.  

**Additional information**

For specification of a statistical model in aa, see the link in the sidebar.

For additional example scripts, see examples provided in the code distribution.




