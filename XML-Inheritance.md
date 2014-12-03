It is also possible to create XML files that inherit the parameters from the standard files, and override a few of them. For example, one can create a site/study/specific version of [[aap_parameters_defaults.xml|https://github.com/rhodricusack/automaticanalysis/blob/devel-share/aa_recipes_and_parametersets/aap_parameters_defaults.xml]], such as [[aap_parameters_defaults_CBSU.xml|https://github.com/rhodricusack/automaticanalysis/blob/devel-share/aa_recipes_and_parametersets/aap_parameters_defaults_CBSU.xml]] (specific for the MRC Cognition and Brain Sciences Unit):
```xml
<?xml version="1.0" encoding="utf-8"?>
<aap xmlns:xi="http://www.w3.org/2001/XInclude">
  <xi:include href="aap_parameters_defaults.xml" parse="xml"/>
  <local>
    <directory_conventions>
    …
    </directory_conventions>
    <options>
    …
    </options>
  </local>
</aap>
```  

in which most of the settings are imported from aap_parameters_defaults.xml using XML Inclusion  (http://www.w3.org/TR/xinclude) and only the path-related settings are redefined in the <local/> section
