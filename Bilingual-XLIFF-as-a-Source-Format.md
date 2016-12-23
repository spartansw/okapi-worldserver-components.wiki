_This page refers to functionality that will be included in release 1.5, and is available on the dev branch._

WorldServer has no support for supporting XLIFF (or other bilingual formats) as a fully bilingual manner.  If you use XLIFF as a source file, the best you can do with a WorldServer is to import the source, translate it, and then write out the translated target, and even this has historically required some tricks.

We solve this problem with a combination of a filter (`Okapi XLIFF Filter`) and an automatic action (`Import XLIFF Target Content`).  This allows for the creation of WorldServer workflows that import both the source and target content from an XLIFF, manipulate it, and then write out an updated XLIFF.  For example, a review workflow might take an existing, translated XLIFF, perform additional review and corrections on it, and then produce a corrected XLIFF as a target asset.

## Using the Okapi XLIFF Filter

The Okapi XLIFF Filter wraps Okapi's XLIFF filter and converts its output to WorldServer segments.  Like all WorldServer SDK filters, this filter can only populate source segments in the WorldServer content model.

This filter can be used on its own as a standalone source-only XLIFF filter, or in conjunction with the automatic action to handle bilingual XLIFFs.

## Using the Import XLIFF Target Content Automatic Action

(WIP)