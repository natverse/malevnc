# Return clio-store body annotations for set of ids or a flexible query

`clio_fields` returns all the fields currently known to exist in the
clio store for a given dataset. A short description...

## Usage

``` r
manc_body_annotations(
  ids = NULL,
  query = NULL,
  json = FALSE,
  config = NULL,
  cache = FALSE,
  update.bodyids = FALSE,
  test = FALSE,
  show.extra = c("none", "user", "time", "all"),
  ...
)

clio_fields(dataset = getOption("malevnc.dataset"))
```

## Arguments

- ids:

  A set of body ids in any form understandable to
  [`manc_ids`](https://natverse.org/malevnc/reference/manc_ids.md)

- query:

  A json query string (see examples or documentation) or an R list with
  field names as elements.

- json:

  Whether to return unparsed JSON rather than an R list (default
  `FALSE`).

- config:

  An optional httr::config (expert use only, must include a bearer
  token)

- cache:

  Whether to cache the result of this call for 5 minutes.

- update.bodyids:

  Whether to update the bodyid associated with annotations based on the
  position field. The default value of this has been switched to `FALSE`
  as of Feb 2022.

- test:

  Whether to unset the clio-store test server (default `FALSE`)

- show.extra:

  Extra columns to show with user/timestamp information.

- ...:

  Additional arguments passed to
  [`pbapply::pblapply`](https://peter.solymos.org/pbapply/reference/pbapply.html)

- dataset:

  short name of the dataset (VNC or CNS)

## Value

An R data.frame or a character vector containing JSON (when
`json=TRUE`). Two additional fields will be added

- original.bodyid When `update.bodyids=TRUE` this field contains the
  original bodyid from Clio whereas `bodyid` contains the updated value
  implied by the position.

- `auto` `TRUE` signals that the record contains only data automatically
  copied over from DVID without any manual annotation.

  See
  [slack](https://flyem-cns.slack.com/archives/C01MYQ1AQ5D/p1628214375055400)
  for details of the position / position type fields.

## Details

Missing values in each output column are filled with NA. But if a whole
column is missing from the results of a particular query then it will
not appear at all.

When neither `query` and `ids` are missing then we return all entries in
the clio store database. This currently includes annotations for all
body ids - even the ones that are no longer current.

## See also

[swagger docs](https://clio-store-vwzoicitea-uk.a.run.app/docs) or
[basic docs from Bill
Katz](https://docs.google.com/document/d/14wzFX6cMf0JcR0ozf7wmufNoUcVtlruzUo5BdAgdM-g/edit).

Other manc-annotation:
[`manc_annotate_body()`](https://natverse.org/malevnc/reference/manc_annotate_body.md),
[`manc_meta()`](https://natverse.org/malevnc/reference/manc_meta.md),
[`manc_point_annotations()`](https://natverse.org/malevnc/reference/manc_point_annotations.md)

## Examples

``` r
if (FALSE) { # \dontrun{
manc_body_annotations(ids=11442)
manc_body_annotations(ids=11442, show.extra='user')
manc_body_annotations(query='{"hemilineage": "0B"}')
manc_body_annotations(query=list(user="janedoe@gmail.com"))
manc_body_annotations(query=list(soma_side="RHS"))
manc_body_annotations(ids=manc_xyz2bodyid(mancneckseeds))
# use clio node to ensure for bodyid consistency
manc_body_annotations(ids=
  manc_xyz2bodyid(mancneckseeds, node="clio"))

# fetch all bodyids
mba=manc_body_annotations()
} # }
clio_fields()
#>   [1] "vfb_id"                     "synonyms"                  
#>   [3] "soma_neuromere_user"        "matching_notes_time"       
#>   [5] "subcluster_time"            "prefix_user"               
#>   [7] "class"                      "instance_time"             
#>   [9] "long_tract_time"            "systematic_type"           
#>  [11] "nt_acetylcholine_prob_user" "systematic_type_user"      
#>  [13] "root_side"                  "confidence_user"           
#>  [15] "matching_notes_user"        "tag"                       
#>  [17] "typing_notes_user"          "neuropils_axonal"          
#>  [19] "long_tract"                 "serial_motif_user"         
#>  [21] "subcluster"                 "nt_acetylcholine_prob"     
#>  [23] "instance_user"              "position_type_user"        
#>  [25] "vfb_id_user"                "subclassabbr_time"         
#>  [27] "vfb_id_time"                "reviewer_user"             
#>  [29] "tag_time"                   "source"                    
#>  [31] "serial_time"                "entry_nerve_user"          
#>  [33] "user_time"                  "nt_gaba_prob_user"         
#>  [35] "tosoma_position_user"       "neuropils_dendritic_user"  
#>  [37] "group_old_time"             "status"                    
#>  [39] "serial"                     "class_user"                
#>  [41] "synonyms_time"              "to_review_time"            
#>  [43] "target_user"                "nt_unknown_prob"           
#>  [45] "status_time"                "fru_dsx_time"              
#>  [47] "neuropils_dendritic"        "soma_position"             
#>  [49] "type_time"                  "long_tract_user"           
#>  [51] "modality_time"              "subclassabbr"              
#>  [53] "exit_nerve_user"            "description_user"          
#>  [55] "tosoma_position_time"       "subcluster_user"           
#>  [57] "subclassabbr_user"          "old_bodyids_time"          
#>  [59] "hemilineage_time"           "prefix_time"               
#>  [61] "position_type_time"         "birthtime_time"            
#>  [63] "root_position_time"         "position"                  
#>  [65] "origin"                     "exit_nerve_time"           
#>  [67] "tosoma_position"            "nt_acetylcholine_prob_time"
#>  [69] "avg_location_user"          "cluster_user"              
#>  [71] "birthtime"                  "receptor_type_time"        
#>  [73] "old_bodyids_user"           "root_side_time"            
#>  [75] "soma_side"                  "hemilineage_user"          
#>  [77] "serial_user"                "neuropils_axonal_time"     
#>  [79] "soma_neuromere"             "nt_unknown_prob_time"      
#>  [81] "naming_user_user"           "group"                     
#>  [83] "root_position"              "predicted_nt_prob_time"    
#>  [85] "reviewer"                   "user"                      
#>  [87] "matching_notes"             "nt_gaba_prob_time"         
#>  [89] "class_time"                 "transmission_user"         
#>  [91] "origin_time"                "naming_user_time"          
#>  [93] "avg_location"               "subclass_user"             
#>  [95] "soma_side_user"             "soma_neuromere_time"       
#>  [97] "cluster_time"               "systematic_type_time"      
#>  [99] "to_review"                  "confidence"                
#> [101] "to_review_user"             "fru_dsx_user"              
#> [103] "entry_nerve"                "source_time"               
#> [105] "nt_gaba_prob"               "soma_position_time"        
#> [107] "nt_glutamate_prob_time"     "serial_motif_time"         
#> [109] "type_user"                  "predicted_nt_prob_user"    
#> [111] "hemilineage"                "position_time"             
#> [113] "user_user"                  "position_type"             
#> [115] "fru_dsx"                    "root_position_user"        
#> [117] "group_old_user"             "nt_unknown_prob_user"      
#> [119] "synonyms_user"              "status_user"               
#> [121] "description_time"           "position_user"             
#> [123] "subclass_time"              "predicted_nt"              
#> [125] "avg_location_time"          "type"                      
#> [127] "neuropils_dendritic_time"   "entry_nerve_time"          
#> [129] "nt_glutamate_prob_user"     "exit_nerve"                
#> [131] "modality_user"              "transmission"              
#> [133] "target_time"                "soma_side_time"            
#> [135] "soma_position_user"         "group_time"                
#> [137] "predicted_nt_user"          "serial_motif"              
#> [139] "target"                     "typing_notes_time"         
#> [141] "modality"                   "predicted_nt_prob"         
#> [143] "source_user"                "transmission_time"         
#> [145] "receptor_type_user"         "naming_user"               
#> [147] "origin_user"                "cluster"                   
#> [149] "bodyid"                     "group_user"                
#> [151] "receptor_type"              "root_side_user"            
#> [153] "prefix"                     "birthtime_user"            
#> [155] "description"                "instance"                  
#> [157] "typing_notes"               "nt_glutamate_prob"         
#> [159] "neuropils_axonal_user"      "old_bodyids"               
#> [161] "reviewer_time"              "group_old"                 
#> [163] "predicted_nt_time"          "subclass"                  
#> [165] "confidence_time"            "tag_user"                  
```
