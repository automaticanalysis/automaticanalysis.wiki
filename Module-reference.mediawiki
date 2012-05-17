= Modules by category =
== Typical general use modules ==
**aamod_autoidentifyseries_timtrio**
Scans the input DICOM files for a single subject, categorizing them by acquisition number (from the DICOM header), and identifying structural and/or fieldmaps.

The following fields are used to identify the structural & fieldmap series:
```xml
<aap>
<directory_conventions>
      <protocol_fieldmap ui='text'>FieldMapping</protocol_fieldmap>
      <protocol_structural ui='text'>MPRAGE</protocol_structural>
</directory_conventions>
</aap>
```

The following fields switch on/off the automatic identification of particular series and control behaviour.

```xml
<aap>
<options>
 <autoidentifystructural desc='Automatically identify structurals?' ui='yesno'>1</autoidentifystructural>
      <autoidentifystructural_chooselast desc='Automatically select last of structurals when there is more than one?' ui='yesno'>0</autoidentifystructural_chooselast>
      <autoidentifystructural_average desc='Average across structurals when there is more than one?' ui='yesno'>0</autoidentifystructural_average>
      <autoidentifystructural_multiple desc='We require several structurals to do complex postprocessing on. e.g. MP2RAGE creates 5 images, which can be ultimately transformed into a single one' ui='yesno'>0</autoidentifystructural_multiple>
      <autoidentifyfieldmaps desc='Automatically identify field maps?' ui='yesno'>1</autoidentifyfieldmaps>
      <autoidentifyfieldmaps_number desc='If field maps exist, how many are there?' ui='yesno'>2</autoidentifyfieldmaps_number>
      <autoidentifytmaps desc='Automatically identify t maps?' ui='yesno'>1</autoidentifytmaps>
```

== Typical structural (T1/T2) processing modules ==
aamod_get_dicom_structural
== Typical fMRI EPI processing modules ==
aamod_