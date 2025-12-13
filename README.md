# City Meetings On Datacenters
This repository contains data and python code used to search city commission meetings for mentions of a proposed datacenter. 

## Data
The data used comes from 2025 city planning meetings archived as pdfs by the City of Victoria, Texas, a city of about 65,500 people slated to develop a nuclear powered datacenter.

## City Commissions
Smaller communities like the City of Vicoria lean on city commission meetings for public discussion of important land use policies and how it will affect residents. By scraping the archives of their meetings, public reactions and local governmental response can be tracked in the context of a national story - datacenter and nuclear proliferation.

## Methodology
The data was analyzed using the keyword context finding python library fuzzy context finder. The twelve meetings constitued a small enought data set to download manually, however, scraping the pdfs through python might be necessary for a deeper dive into prior years.

## Analysis
The data analysis was performed in the following Jupyter notbook, using the Python programming language.

## Keywords 
Once downloaded, the pdfs were iterated through, searching for matches of keywords like "data center", "crypto", "nuclear", and "Crusoe", the private company developing the project.

## Results
The results pointed to the various mentions of the keywords in city land use planning meetings. Some results were helpful while others were redundant or off-topic (related to other data).

Results that directly tracked discussions, presentations, or statute ammenments on datacenters were the most helpful, and could be vital to building a story on how local governments handle datacenters, versus how communities respond to those choices. Little to now community response was tracked in the data. But this approach could be used in other communities or for longer periods of time. 





