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
#>   [1] "soma_neuromere_time"        "subclass_time"             
#>   [3] "exit_nerve_time"            "serial_time"               
#>   [5] "instance"                   "old_bodyids"               
#>   [7] "nt_unknown_prob_time"       "transmission_time"         
#>   [9] "root_position"              "to_review_user"            
#>  [11] "reviewer"                   "exit_nerve"                
#>  [13] "subclassabbr_user"          "bodyid"                    
#>  [15] "subclassabbr"               "fru_dsx_user"              
#>  [17] "subclass"                   "soma_side_user"            
#>  [19] "prefix_user"                "vfb_id"                    
#>  [21] "matching_notes_user"        "cluster_user"              
#>  [23] "predicted_nt"               "modality_time"             
#>  [25] "serial"                     "nt_glutamate_prob_user"    
#>  [27] "class_time"                 "status_user"               
#>  [29] "exit_nerve_user"            "tag"                       
#>  [31] "subclass_user"              "soma_neuromere_user"       
#>  [33] "nt_gaba_prob_user"          "status"                    
#>  [35] "position_type"              "confidence_user"           
#>  [37] "avg_location_user"          "soma_side_time"            
#>  [39] "type"                       "receptor_type_time"        
#>  [41] "description"                "predicted_nt_user"         
#>  [43] "systematic_type"            "transmission_user"         
#>  [45] "soma_position_user"         "matching_notes"            
#>  [47] "source"                     "status_time"               
#>  [49] "entry_nerve_user"           "origin"                    
#>  [51] "fru_dsx"                    "tag_user"                  
#>  [53] "hemilineage_time"           "synonyms"                  
#>  [55] "user_time"                  "position"                  
#>  [57] "nt_acetylcholine_prob_user" "instance_time"             
#>  [59] "target_time"                "to_review_time"            
#>  [61] "root_position_time"         "cluster_time"              
#>  [63] "group_old_user"             "type_user"                 
#>  [65] "tosoma_position_user"       "cluster"                   
#>  [67] "nt_glutamate_prob"          "neuropils_axonal_user"     
#>  [69] "nt_gaba_prob"               "neuropils_dendritic_time"  
#>  [71] "old_bodyids_user"           "soma_side"                 
#>  [73] "naming_user_user"           "birthtime_time"            
#>  [75] "long_tract_user"            "nt_unknown_prob_user"      
#>  [77] "birthtime_user"             "position_type_time"        
#>  [79] "confidence"                 "prefix"                    
#>  [81] "root_position_user"         "synonyms_user"             
#>  [83] "instance_user"              "soma_neuromere"            
#>  [85] "group_old_time"             "description_time"          
#>  [87] "birthtime"                  "transmission"              
#>  [89] "hemilineage"                "typing_notes"              
#>  [91] "subcluster"                 "predicted_nt_prob"         
#>  [93] "subcluster_time"            "source_user"               
#>  [95] "root_side_user"             "nt_glutamate_prob_time"    
#>  [97] "modality"                   "origin_user"               
#>  [99] "soma_position_time"         "neuropils_dendritic_user"  
#> [101] "matching_notes_time"        "serial_motif_user"         
#> [103] "vfb_id_time"                "target"                    
#> [105] "target_user"                "nt_acetylcholine_prob_time"
#> [107] "position_time"              "group_user"                
#> [109] "neuropils_axonal_time"      "receptor_type"             
#> [111] "reviewer_time"              "soma_position"             
#> [113] "long_tract_time"            "confidence_time"           
#> [115] "nt_acetylcholine_prob"      "long_tract"                
#> [117] "serial_motif_time"          "predicted_nt_time"         
#> [119] "entry_nerve"                "prefix_time"               
#> [121] "naming_user_time"           "neuropils_dendritic"       
#> [123] "root_side_time"             "class"                     
#> [125] "group"                      "vfb_id_user"               
#> [127] "nt_unknown_prob"            "source_time"               
#> [129] "class_user"                 "to_review"                 
#> [131] "position_user"              "avg_location"              
#> [133] "predicted_nt_prob_user"     "modality_user"             
#> [135] "type_time"                  "systematic_type_user"      
#> [137] "fru_dsx_time"               "root_side"                 
#> [139] "predicted_nt_prob_time"     "receptor_type_user"        
#> [141] "typing_notes_user"          "origin_time"               
#> [143] "description_user"           "group_old"                 
#> [145] "user_user"                  "avg_location_time"         
#> [147] "entry_nerve_time"           "reviewer_user"             
#> [149] "neuropils_axonal"           "old_bodyids_time"          
#> [151] "serial_motif"               "user"                      
#> [153] "group_time"                 "serial_user"               
#> [155] "synonyms_time"              "tosoma_position"           
#> [157] "position_type_user"         "tosoma_position_time"      
#> [159] "typing_notes_time"          "nt_gaba_prob_time"         
#> [161] "systematic_type_time"       "subcluster_user"           
#> [163] "subclassabbr_time"          "tag_time"                  
#> [165] "hemilineage_user"           "naming_user"               
```
