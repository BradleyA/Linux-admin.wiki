

Linux-admin/github-repository-traffic/

Goals:

    View repository traffic historical data with more depth than 14 days on GitHub

    Download repository traffic data from GitHub (min: 14 days), use cron for scheduling
        Downloaded data includes all repository traffic data
    Parse repository traffic data for views and clones data to be used in table.md files
        Create clone.table.md markdown file
        Create view.table.md markdown file
    Store raw and parsed data files, tables.md
        Short term storage policy:
            Keep all files for two years
            Include parse.repository.data.sh script used each year
        Long term storage policy:
            Group data yearly and include parse.repository.data.sh script used that year
            After five years only keep downloaded data and parse.repository.data.sh script used that year
    Upload markdown (*.md) files to GitHub repository in /images directory
    Update README.md file in Traffic section (img.shields.io) with latest tables and totals img.shields.io include link to images/tables

    Then automate with cron, scripts, Docker containers, Serverless Functions, that would be a good day

