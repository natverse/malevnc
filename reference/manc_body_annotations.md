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
#>   [1] "soma_neuromere"             "soma_position"             
#>   [3] "nt_gaba_prob_time"          "serial"                    
#>   [5] "long_tract_user"            "to_review_time"            
#>   [7] "group_old_time"             "group_time"                
#>   [9] "naming_user"                "group_user"                
#>  [11] "prefix_time"                "vfb_id"                    
#>  [13] "modality_time"              "neuropils_axonal_user"     
#>  [15] "confidence_time"            "source_time"               
#>  [17] "birthtime_time"             "nt_unknown_prob_user"      
#>  [19] "fru_dsx"                    "subclass_time"             
#>  [21] "neuropils_axonal"           "serial_time"               
#>  [23] "systematic_type_time"       "group_old"                 
#>  [25] "type_user"                  "soma_side_user"            
#>  [27] "instance_time"              "root_side_user"            
#>  [29] "description_user"           "tosoma_position_time"      
#>  [31] "hemilineage"                "group"                     
#>  [33] "modality"                   "tag"                       
#>  [35] "position"                   "old_bodyids"               
#>  [37] "reviewer_user"              "source_user"               
#>  [39] "fru_dsx_time"               "position_time"             
#>  [41] "neuropils_dendritic_time"   "old_bodyids_user"          
#>  [43] "synonyms_user"              "vfb_id_user"               
#>  [45] "neuropils_dendritic_user"   "matching_notes_user"       
#>  [47] "nt_unknown_prob"            "serial_motif_user"         
#>  [49] "old_bodyids_time"           "to_review"                 
#>  [51] "entry_nerve_user"           "subcluster_user"           
#>  [53] "subclassabbr_user"          "predicted_nt_user"         
#>  [55] "source"                     "receptor_type"             
#>  [57] "position_user"              "root_position_user"        
#>  [59] "root_position_time"         "entry_nerve"               
#>  [61] "position_type"              "synonyms"                  
#>  [63] "nt_gaba_prob_user"          "receptor_type_user"        
#>  [65] "class_time"                 "systematic_type_user"      
#>  [67] "cluster"                    "nt_glutamate_prob_user"    
#>  [69] "transmission_user"          "nt_acetylcholine_prob_time"
#>  [71] "soma_side_time"             "predicted_nt_prob"         
#>  [73] "prefix_user"                "nt_glutamate_prob_time"    
#>  [75] "type"                       "matching_notes"            
#>  [77] "modality_user"              "matching_notes_time"       
#>  [79] "soma_neuromere_time"        "cluster_time"              
#>  [81] "confidence"                 "predicted_nt_prob_time"    
#>  [83] "tosoma_position_user"       "soma_side"                 
#>  [85] "subcluster"                 "class"                     
#>  [87] "birthtime"                  "reviewer_time"             
#>  [89] "status_user"                "user_user"                 
#>  [91] "target_user"                "origin_user"               
#>  [93] "instance_user"              "position_type_user"        
#>  [95] "typing_notes_user"          "nt_unknown_prob_time"      
#>  [97] "nt_gaba_prob"               "bodyid"                    
#>  [99] "group_old_user"             "avg_location"              
#> [101] "nt_acetylcholine_prob_user" "tosoma_position"           
#> [103] "neuropils_dendritic"        "typing_notes"              
#> [105] "serial_user"                "neuropils_axonal_time"     
#> [107] "transmission_time"          "synonyms_time"             
#> [109] "target_time"                "avg_location_user"         
#> [111] "fru_dsx_user"               "subclassabbr"              
#> [113] "nt_acetylcholine_prob"      "class_user"                
#> [115] "root_position"              "soma_position_time"        
#> [117] "confidence_user"            "subclassabbr_time"         
#> [119] "subclass"                   "status_time"               
#> [121] "naming_user_user"           "serial_motif_time"         
#> [123] "receptor_type_time"         "nt_glutamate_prob"         
#> [125] "target"                     "reviewer"                  
#> [127] "avg_location_time"          "entry_nerve_time"          
#> [129] "exit_nerve_time"            "subclass_user"             
#> [131] "tag_time"                   "subcluster_time"           
#> [133] "hemilineage_time"           "predicted_nt"              
#> [135] "prefix"                     "type_time"                 
#> [137] "long_tract"                 "naming_user_time"          
#> [139] "exit_nerve"                 "cluster_user"              
#> [141] "vfb_id_time"                "position_type_time"        
#> [143] "typing_notes_time"          "soma_neuromere_user"       
#> [145] "hemilineage_user"           "transmission"              
#> [147] "serial_motif"               "origin_time"               
#> [149] "long_tract_time"            "predicted_nt_time"         
#> [151] "description"                "status"                    
#> [153] "systematic_type"            "exit_nerve_user"           
#> [155] "root_side"                  "predicted_nt_prob_user"    
#> [157] "soma_position_user"         "description_time"          
#> [159] "to_review_user"             "birthtime_user"            
#> [161] "user"                       "user_time"                 
#> [163] "instance"                   "origin"                    
#> [165] "root_side_time"             "tag_user"                  
```
