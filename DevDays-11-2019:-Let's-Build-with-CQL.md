## Let's Build with CQL

### Quality Measurement Exercises

We will be using the following online editor to complete CQL exercises quality measurement using FHIR STU3:

[CQL Runner](http://cql-runner.dataphoria.org)

**NOTE** this editor will NOT save your progress! If you reload the page or switch to another example, your work will be lost.  

Find the exercises in the examples tab.

Alternatively, you may use the Atom Editor for authoring, which has a language-cql plugin that provides syntax highlighting and semantic validation.

Download: https://atom.io
Install package from command line: `apm install language-cql@2.0.11`
If the package does not appear to be working, use the ctrl+shift+p (command for Mac) and select the Window: Reload option.

Then create a file with .cql extension and copy-paste the example from the CQL Runner.

#### Use Cases
-  Colorectal Cancer Screening
-  Cervical Cancer Screening

#### References:
-  [CQL Specification Operations Appendix](https://cql.hl7.org/STU3/09-b-cqlreference.html)
-  [HEDIS Implementation Guide Profiles](http://build.fhir.org/ig/cqframework/hedis-ig/profiles.html)
-  [STU3 FHIR Resources](http://hl7.org/fhir/STU3/resourcelist.html)

### CDS Exercises

During the hands-on session of the tutorial, you will learn how decision support can be represented in FHIR, and how that decision support can be shared, evaluated, and integrated with existing systems to help facilitate delivery of evidence into practice.

After completing this tutorial, you will be able to:
-  Instantiate and populate a CQF Ruler with Opioid CDS Content
-  Validate the functionality of the resulting CQF Ruler
-  Understand how that service can be integrated with existing EHRs using CDS Hooks


Walk through the [Opioid CDS Quick Start](http://build.fhir.org/ig/cqframework/opioid-cds/quick-start.html).

If you're not comfortable with deploying the CDS service locally, feel free to use the CDS service at http://measure.eval.kanvix.com/cqf-ruler-dstu3/cds-services.

I can provide additional requests if you finish the quick start guide early.

Have fun, and remember to ask for help if you get stuck!