Try to use standardized species names (and/or codes) in Cheadle Center data sets. 

Some sources of authoritative/up-to-date species names:

# Plants:    
* Calflora https://www.calflora.org/search.html
* Jepson eFlora https://ucjeps.berkeley.edu/eflora/  
  -  see https://ucjeps.berkeley.edu/cgi-bin/get_JM_name_data 
* For nationally-standardized species names (& codes), consider using USDA PLANTS list: https://plants.sc.egov.usda.gov/ 

    
# California herp list:
  -  "ESTABLISHED EXTANT AMPHIBIANS AND REPTILES OF CALIFORNIA (206 SPECIES)" from the Center for North American Herpetology (CNAH): https://cnah.org/state.aspx?state=California (would be nice to find this in tabular format and confirm whether the common names are standardized/authoritative)
  
# Mammals:
  -  for standardized names of mammals, should use the Mammal Diversity Database (MDD), published by the American Society of Mammalogists: https://www.mammaldiversity.org/


# Birds 

UPDATE: As of 2026 eBird is adopting the unified, global AviList taxonomy.

So using updated eBird/Clements taxonomy (from an updated downloaded spreadsheet or from an updated installation of the auk R package) should be equivalent to using AviList (https://www.avilist.org/)

But there is also an Avilist R package: https://cran.r-project.org/web/packages/avilistr/index.html

Prior options that had minor differences:  
  - AOS checklist of North American birds: https://checklist.americanornithology.org/
  - eBird/Clements checklist: https://www.birds.cornell.edu/clementschecklist/
  - AviList https://www.avilist.org/checklist/v2025/
 
Avibase has useful tools for comparing different taxonomies: https://avibase.bsc-eoc.org/compare.jsp?

# General tools: 

Some tools for standardizing taxonomic names (not a comprehensive list):

-  **rgbif**: https://www.gbif.org/tool/81747/rgbif
-  **taxize**: https://github.com/ropensci/taxize
-  **taxadb**: https://github.com/ropensci/taxadb
-  **worrms**: for marine species
-  **plantR**: for plants
