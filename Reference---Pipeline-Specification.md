## Pipeline Specification

Regardless of the type of analysis (task-based, resting state, VBM, diffusion, etc.) or imaging modality (fMRI, EEG, MEG, etc.), specification of an analysis pipeline in aa requires two files: a **tasklist** and a **userscript**. The tasklist is an XML specification of the processing steps to apply, and the userscript provides parameter customization and execution control.

This reference page demonstrates a minimal sample pipeline specification. See the documentation tutorial and the example directory in the code repository for more complete examples.

### The Taskist

The tasklist is an XML specification of the pipeline. The entries are selected from a collection of aa "modules", each of which implements a specific processing task. A module name begins with the prefix _aamod__ followed by a name intended to describe the function of the module. Most modules have parameters or an input or output which you may need to be customized -- this can be done either in the userscript or tasklist (see FAQ: How do I change a module parameter? and FAQ: How (and why) do I rename a stream?). 

There are currently over 200 modules offered by aa. See this [sidebar link](https://github.com/automaticanalysis/automaticanalysis/wiki/Module-reference
) for a list.

### The Userscript

The userscript is a Matlab mfile. The userscript can contain any valid Matlab code, but some custom functionality is required to interact with aa. This takes the form of setting fields in a Matlab struct (called aap by convention), either directly or using one of the aa provided utiiity functions. Once the parameter structure is complete, it is passed to the aa scheduler when will then run the analysis.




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
        <module><name>aamod_smooth</name></module>   
    
        </main>

    </tasklist> 
    </aap>


USERSCRIPT

	aa_ver5;
	aap = aarecipe('/path/to/tasklist');
	aap.directory_conventions.root = '/path/to/bigdisk';
	aap.directory_conventions.analysisid = 'basic';
	aap.directory_conventions.rawdatadir = '/path/to/toplevel/BIDS';
	aap = aas_processBIDS(aap);
	aa_doprocessing(aap);


The tasklist begins with an initialization module, which is followed by a selection of six modules that implement standard fMRI preprocessing.

The userscript begins by initializing the aa (version 5) engine by calling `aa_ver5`, then the aap struct is initialized. Parameter customization follows, which includes specification of a root directory, a directory under root where aa will write analysis results, and a full pathname to the location of the data (unspecified parameters use the default value defined in the aa parameter file). The code then reads the data (a BIDS dataset is assumed here for simplicity) and finally passes the completed aap struct to `aa_doprocessing` to begin the analysis.

You run the analysis by executing the userscript from within Matlab.

Although the example shown here is somewhat artificial -- you will typically customize module options and define a statistical model in your analysis -- it is a proper and complete specification of a fMRI preprocessing pipeline in aa.  

See [this link](https://github.com/automaticanalysis/automaticanalysis/wiki/Example-Scripts) in the sidebar for a list of example scripts included in the code distribution, as well as a tutorial introduction to implementing a complete fMRI pipeline in aa.