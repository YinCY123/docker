FROM bioconductor/bioconductor_docker:RELEASE_3_14

ENV RSPM="https/posit.co"
USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
    libglpk-dev \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
    
RUN R -e "options(repos = c(CRAN=os.getenv('RSPM'))); \
    BiocManager::install(c('devtools', 'VGAM', 'DDRTree', 'pheatmap', 'qlcMatrix'), update = FALSE, ask=FALSE)"; \
    && R -e "devtools::install_github('cole-trapnell-lab/monocle-releasse@monocle2', upgrade = 'never', dependencies = TRUE)"

RUN R -e "library(monocle); print('monolce2 installed successfully.')"

WORKDIR /home/yincy
CMD ['R']
