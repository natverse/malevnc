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
#>   [1] "avg_location_time"          "tag"                       
#>   [3] "neuropils_dendritic_time"   "nt_unknown_prob"           
#>   [5] "old_bodyids_time"           "fru_dsx_time"              
#>   [7] "birthtime_time"             "nt_gaba_prob_time"         
#>   [9] "instance"                   "predicted_nt_user"         
#>  [11] "group"                      "prefix"                    
#>  [13] "root_position_user"         "modality"                  
#>  [15] "vfb_id_user"                "user"                      
#>  [17] "neuropils_axonal"           "to_review"                 
#>  [19] "nt_unknown_prob_user"       "to_review_time"            
#>  [21] "synonyms"                   "fru_dsx_user"              
#>  [23] "bodyid"                     "nt_acetylcholine_prob"     
#>  [25] "position_type_user"         "reviewer_user"             
#>  [27] "hemilineage_time"           "group_old_time"            
#>  [29] "matching_notes_time"        "neuropils_axonal_time"     
#>  [31] "receptor_type"              "root_side_user"            
#>  [33] "nt_glutamate_prob_user"     "root_side"                 
#>  [35] "subclass_user"              "position_time"             
#>  [37] "receptor_type_user"         "tag_time"                  
#>  [39] "prefix_time"                "systematic_type_user"      
#>  [41] "exit_nerve_user"            "group_time"                
#>  [43] "fru_dsx"                    "instance_time"             
#>  [45] "position_type_time"         "origin_user"               
#>  [47] "source_time"                "serial_user"               
#>  [49] "tosoma_position_time"       "confidence_user"           
#>  [51] "cluster"                    "nt_gaba_prob_user"         
#>  [53] "soma_side"                  "transmission_user"         
#>  [55] "target_time"                "group_old"                 
#>  [57] "old_bodyids"                "systematic_type"           
#>  [59] "prefix_user"                "class_time"                
#>  [61] "root_side_time"             "predicted_nt_prob"         
#>  [63] "subcluster_time"            "exit_nerve_time"           
#>  [65] "systematic_type_time"       "reviewer_time"             
#>  [67] "entry_nerve_time"           "transmission_time"         
#>  [69] "confidence"                 "transmission"              
#>  [71] "origin_time"                "position_type"             
#>  [73] "birthtime"                  "soma_position_time"        
#>  [75] "avg_location_user"          "tosoma_position_user"      
#>  [77] "soma_side_time"             "soma_position"             
#>  [79] "type"                       "entry_nerve"               
#>  [81] "confidence_time"            "source_user"               
#>  [83] "entry_nerve_user"           "naming_user_time"          
#>  [85] "position_user"              "description_user"          
#>  [87] "serial_motif_time"          "modality_user"             
#>  [89] "predicted_nt_prob_time"     "avg_location"              
#>  [91] "neuropils_dendritic_user"   "matching_notes_user"       
#>  [93] "hemilineage"                "old_bodyids_user"          
#>  [95] "vfb_id_time"                "group_user"                
#>  [97] "status_time"                "naming_user_user"          
#>  [99] "soma_position_user"         "receptor_type_time"        
#> [101] "group_old_user"             "instance_user"             
#> [103] "target"                     "to_review_user"            
#> [105] "nt_glutamate_prob_time"     "reviewer"                  
#> [107] "predicted_nt_time"          "subclassabbr_user"         
#> [109] "long_tract"                 "tosoma_position"           
#> [111] "exit_nerve"                 "soma_neuromere_user"       
#> [113] "status"                     "soma_side_user"            
#> [115] "subclassabbr"               "target_user"               
#> [117] "position"                   "soma_neuromere_time"       
#> [119] "source"                     "description_time"          
#> [121] "subclassabbr_time"          "serial_motif_user"         
#> [123] "subclass_time"              "nt_acetylcholine_prob_user"
#> [125] "serial_motif"               "synonyms_user"             
#> [127] "status_user"                "root_position_time"        
#> [129] "predicted_nt_prob_user"     "long_tract_time"           
#> [131] "cluster_user"               "root_position"             
#> [133] "user_user"                  "naming_user"               
#> [135] "subcluster"                 "user_time"                 
#> [137] "matching_notes"             "neuropils_axonal_user"     
#> [139] "tag_user"                   "synonyms_time"             
#> [141] "description"                "typing_notes"              
#> [143] "nt_gaba_prob"               "subcluster_user"           
#> [145] "nt_glutamate_prob"          "type_time"                 
#> [147] "predicted_nt"               "nt_acetylcholine_prob_time"
#> [149] "neuropils_dendritic"        "origin"                    
#> [151] "typing_notes_user"          "nt_unknown_prob_time"      
#> [153] "serial"                     "class_user"                
#> [155] "vfb_id"                     "type_user"                 
#> [157] "typing_notes_time"          "modality_time"             
#> [159] "class"                      "long_tract_user"           
#> [161] "soma_neuromere"             "birthtime_user"            
#> [163] "subclass"                   "hemilineage_user"          
#> [165] "serial_time"                "cluster_time"              
```
