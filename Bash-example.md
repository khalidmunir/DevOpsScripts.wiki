Welcome to the DevOpsScripts wiki!

#!/bin/bash

# sudo apt-get install -y jq

set -x


# Azure DevOps organization URL and project name
organizationURL="https://dev.azure.com/[OrgName]"
projectName="[ProjName]"

# Personal Access Token (PAT) with appropriate permissions
pat="[ACCESSTOKEN]"

# Work Item Query Parameters
queryURL="$organizationURL/$projectName/_apis/wit/wiql?api-version=6.0"



# Construct the Wiql query to fetch work items in the current sprint
# Construct the Wiql query to fetch work items in the current sprint
# Construct the Wiql query to fetch work items in the current sprint
sprintQuery="{\"query\": \"Select [System.Id], [System.Title], [System.State], [System.ChangedDate] From WorkItems Where [System.IterationPath] Under '$projectName\\\\[QueryName]' Order By [System.ChangedDate] Desc\"}"


curl -X POST -H "Authorization: Basic $(echo -n ":$pat" | base64)" -H "Content-Type: application/json" -d "$sprintQuery" "$queryURL"

# Get Work Items
response=$(curl -X POST -H "Authorization: Basic $(echo -n ":$pat" | base64)" -H "Content-Type: application/json" -d "$sprintQuery" "$queryURL")

# Check if the response contains valid data
if [ "$(echo "$response" | jq '. | length')" -gt 0 ] && [ "$(echo "$response" | jq -r '.workItems | length')" -gt 0 ]; then
    workItems=$(echo "$response" | jq -r '.workItems[]')

    for workItem in "${workItems[@]}"; do
    workItemID=$(echo "$workItem" | jq -r '.id')
    workItemURL=$(echo "$workItem" | jq -r '.url')

# workItemURL="$organizationURL/$projectName/_apis/wit/workitems/$workItemID?api-version=6.0"

        # Fetch individual work item details
        curl -s -H "Authorization: Basic $(echo -n ":$pat" | base64)" -H "Content-Type: application/json" "$workItemURL"

    # echo $workItemDetails

    echo "Work Item Number: $workItemID - URL: $workItemURL"
done
else
    echo "No work items found or an error occurred while fetching data."
fi