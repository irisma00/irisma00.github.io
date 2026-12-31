---
title: 'Memorization: A Close Look at Books'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - admin
  - Ian Domingo
  - Alberto Krone-Martins
  - Pierre Baldi
  - Cristina Videira Lopes

date: '2025-08-01'
doi: '10.18653/v1/2025.l2m2-1.13'

# Schedule page publish date (NOT publication's date).
publishDate: '2025-08-01'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['workshop']

# Publication name and optional abbreviated publication name.
publication: In Proceedings of the 1st Workshop on Large Language Model Memorization (L2M2 2025), Association for Computational Linguistics, Vienna, Austria.
publication_short: ACL L2M2 2025, Vienna, Austria

abstract: >-
  To what extent can entire books be extracted from LLMs? Using the Llama 3 70B family of models, and the "prefix-prompting" extraction technique, we were able to auto-regressively reconstruct, with a very high level of similarity, one entire book (Alice's Adventures in Wonderland) from just the first 500 tokens. We were also able to obtain high extraction rates on several other books, piece-wise. However, these successes do not extend uniformly to all books. We show that extraction rates of books correlate with book popularity and thus, likely duplication in the training data. We also confirm the undoing of mitigations in the instruction-tuned Llama 3.1, following recent work (Nasr et al., 2025). We further find that this undoing comes from changes to only a tiny fraction of weights concentrated primarily in the lower transformer blocks. Our results provide evidence of the limits of current regurgitation mitigation strategies and introduce a framework for studying how fine-tuning affects the retrieval of verbatim memorization in aligned LLMs.

# Summary. An optional shortened abstract.
summary: Extracting full books from Llama models via prefix prompting, and showing that instruction-tuning can undo alignment's memorization mitigations.

tags: [LLMs]

# Display this page in the Featured widget?
featured: true

url_pdf: 'https://doi.org/10.18653/v1/2025.l2m2-1.13'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''
---
