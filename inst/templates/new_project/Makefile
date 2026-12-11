# Rule
# target : prerequisite1 prerequisite2 prerequisite3
#	(tab)recipe

#.PHONY : all
#all : phony_target1 phony_target2

#.PHONY : phony_target1
#phony_target1 : target1 target2

#.PHONY : phony_target2
#phony_target2 : target3

## Comment 1
#target1 : prereq1.R data0.csv data1.RDS
#  R CMD BATCH --no-save --no-restore prereq1.R prereq1_out.Rout

## Comment 2
#target2 : prereq2.py data2.csv
#  python prereq2.py

# Comment 3
#target3 : prereq3.qmd
#  quarto render prereq3.qmd

################################################################################
#
# Part 1: Data for data analysis
#
# Run scripts to generate dataset for data analysis
#
################################################################################

data/process/data_name.csv: \
code/get_data_name.R\
data/raw/data_name.csv
	Rscript code/get_data_name.R


################################################################################
#
# Part 2: Formal data analysis
#
# Run scripts to fit models, etc.
#
################################################################################

data/RDSmodel/model_name.rds: \
code/bayes_model.R\
code/get_tidy_data.R\
data/process/data_name.csv
	Rscript code/bayes_model.R


################################################################################
#
# Part 3: Figure and table generation
#
# Run scripts to generate figures
#
################################################################################

results/figures/fig_name.pdf results/figures/fig_name.png &: \
code/plot_fig_name.R\
code/get_tidy_data.R\
data/process/data_name.csv
	Rscript code/plot_fig_name.R
	rm Rplots.pdf

################################################################################
#
# Part 4: Pull it all together
#
# Render the manuscript
#
################################################################################
manuscript/manuscript.pdf manuscript/manuscript.docx &: \
manuscript/manuscript.Rmd\
data/process/data_name.csv\
manuscript/fig_name.pdf\
manuscript/xxxx.csl\
manuscript/references.bib
	R -e 'rmarkdown::render("manuscript/manuscript.Rmd", output_format="all")'

