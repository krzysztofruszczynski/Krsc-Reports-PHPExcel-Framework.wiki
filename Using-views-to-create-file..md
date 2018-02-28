From v1.2.0, views and service for creating reports were implemented.

# Views
Every view have to extend KrscReports\Views\AbstractView class. Currently library implements:
* KrscReports\Views\SingleTable - ordinary table with header
* KrscReports\Views\SingleTableWithFilters - in addition to single table, it has table at the beginning with selected filters
* KrscReports\Views\SingleTableWithGraphs - in addition to single table, it allows to create graph with source data from that table
* KrscReports\Views\CompositeView - it can store theoretically unlimited number of other views. Each view can be configured separately before adding it to composite or later by using reference

# Service
Project is adapted to be used by Symfony and work with its service architecture. Therefore KrscReports\Service class is implemented. This class can be used to create any kind of report. Due to its configuration mechanisms, we are able to customize many features of report.
## Example YAML configuration
`    reporting.example:
        class: KrscReports\Service
        # arguments: array with columns, translator service instance (optional), translator domain
        arguments: ['%reporting.example.columns%', '@KrscReports\ColumnTranslatorService', reporting]
        calls:
            - [setFileName, ['%reporting.example.file_name%']] 
            - [setReportView, ['@KrscReports\Views\SingleTable', '%reporting.example.options%']]`