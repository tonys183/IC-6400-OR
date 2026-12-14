# IC-6400 — Operations Research

<p align="center">
  <img alt="R" src="https://img.shields.io/badge/R-276DC3?style=plastic&logo=r&logoColor=white">
  <a href="LICENSE"><img alt="License GPL-3.0" src="https://img.shields.io/github/license/tonys183/IC-6400-IO?style=plastic&label=License&logo=opensourceinitiative&logoColor=white"></a>
</p>

<p align="center">
  <a href="#assignment-1-bibliometric-analysis">Assignment 1</a> · <a href="#assignment-2-analysis-of-an-mm1-queueing-system">Assignment 2</a>
</p>

Repository for the Operations Research course (IC-6400).

## Assignment 1 (Bibliometric analysis)

The assignment was to analyze scientific literature related to Operations Research to study its evolution, the most relevant authors and sources, and the main lines of research. The work included scientific output indicators, a keyword co-occurrence network, a thematic map, and an additional analysis of collaboration among authors.

The work used PubMed bibliographic records and a cleaned database, processed with an R script using `bibliometrix`, `igraph`, and `ggplot2`. The code generates descriptive tables and figures for annual output, co-occurrence, thematic structure, and scientific collaboration. The folder includes the bibliographic databases, analysis code, figures, and appendices for reproducing the data preparation.

## Assignment 2 (Analysis of an M/M/1 queueing system)

The assignment was to study a real single-queue, single-server system using arrival and service time data. The objective was to assess whether the observations fit the Poisson and exponential distributions, estimate arrival and service rates, and analyze indicators such as server utilization, the average number of units in the queue, and waiting times.

An R script was developed to import the data from Excel, prepare arrival, waiting, and service times, and perform chi-square goodness-of-fit tests. The `queuecomputer` package was also used to reproduce service with one server and obtain daily summaries, along with calculating the theoretical measures of the M/M/1 model. The folder includes the script, the data used, the specification, and the reference articles.
