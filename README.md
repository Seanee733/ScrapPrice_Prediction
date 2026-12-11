# STEEL CUT: Scrap-Price Forecasting and Decision Support

A five-person team project completed in 2023 in collaboration with MTDATA Co., Ltd.

## Project motivation

A forecast becomes useful when someone can examine what it means for a decision. STEEL CUT brought scrap-price forecasts, historical trends, and supporting indicators into a dashboard intended to support inspection of purchasing-relevant information.

## My contribution

I served as project manager, coordinating the team and the interface's information structure, and authored the Gantt chart, SRS, functional spec, and final delivery report. I reviewed recent forecasting studies and proposed DLinear as the team's main modeling approach, designed and built the initial React/CSS interface, and contributed to model optimization. I also led client meetings and presented the final results to MTDATA Co., Ltd. leadership. The dashboard connected an overview with forecasts, supporting data, and explanatory help. Modeling, implementation, and the resulting product were team efforts.

## What this repository contains

- [modeling/](modeling/): Forecasting notebooks, including DLinear, Prophet, random-forest, and XGBoost explorations.
- [react_dashboard/](react_dashboard/): Dashboard interface source files.
- [DB/](DB/): Database scripts and project data files.
- [Development report](ScrapPricePrediction_DevelopmentCompletionReport.pdf) and [presentation](ScrapPricePrediction_Presentation.pdf): Historical project documentation.
- [Demonstration video](Web_Platform_Demonstration.mp4): A record of the project interface.

## Status and scope

This repository preserves a historical team project. The original workflow ran locally with manual data updates; it is not a maintained live forecasting service. Automated updates and retraining were proposed extensions, rather than established operating features.

The project explored support for procurement decisions. It did not measure cost savings, carbon-emission reductions, or usability outcomes. Model results in the historical materials should be read in the context of their evaluation setup, rather than as evidence of real-world purchasing benefits.

The repository contains project components and documentation; it does not currently provide a complete, verified setup guide for reproducing the full application.

## Further context

See [Systems & Demos](https://sean733.net/design/) for the portfolio presentation. The English interface demonstration there is a reconstructed front-end demo; it is not connected to live data or deployed prediction models.
