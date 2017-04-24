Currently the LINQ provider does *not* support:
* Any methods in the where statement other than the methods specified in [[Supported LINQ features|Supported-LINQ-features]]
* LINQ Select statements 
* LINQ join statements as there is no easy way to translate these to the archive agent. Joining is possible but this needs to be done in the model definition using the dynamic archive provider and the dot-syntax (see [[custom query models|Customer query models]]). 