## 0.6.1
* remove formatting 
* WSClient
    * JAPI-24 Fix ANTLR Casing issues               
    * Changed ecl.g4 to eclrecord.g4, eclInfo to EclRecordInfo, EclReader to EclRecordReader, Utils.GetEcl to Utils.GetRecordEcl
    * Handle getFileData for child datasets 
    * Handle superkeys 
    * Rename GetRecordEcl to getRecordEcl 
    * add file type 
    * add filetype to child recordsets 
    * fix maxcount issue 
    * handle recursive nested datasets & complex xpath parameters & kel record defs that have non-inline unnamed nested dataset defs 
    * handle set of fields and xpath/etc options 
    * read child datasets 
    * removed incorrect generated comment 
    * update to handle inline single-record rows                     

## 0.6.2
* RDFIngest
    * JAPI-32 WsClient Connection fix, default RDF2HPCC values

## 0.6.3
* RDFIngest
    * JAPI-5 Added feature to allow user defined ecl file for stats 
* WSClient
    * JAPI-35 JAPI-30 Serialization of DelimitedDataOptions and EclRecordInfo
    * JAPI-37 WsDfu rebuilt using Pastrana wsdl
    * JAPI-34-2 unversioned is latest build.  versioned old interface.

## 0.6.4
* WSClient
    * JAPI-41 Add WuRun update to wsworkunits generated code
    * Check for errors in submitted workunit before running
    * JAPI-44 Filter actual errors in wsworkunitsclient