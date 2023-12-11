# Define variables
$organizationURL = "https://dev.azure.com/{Org}"
$projectName = "{Prj}"
$pat = "{pat}"
$savedQueryId = "{queryId}"  # Replace this with your saved query ID
$queryURL = "$organizationURL/$projectName/_apis/wit/wiql/$($savedQueryId)?api-version=6.0"

# Function to calculate time difference in hours
function Get-TimeDifferenceInHours {
    param (
        [datetime]$startTime,
        [datetime]$endTime
    )
    $timeDifference = New-TimeSpan -Start $startTime -End $endTime
    return $timeDifference.TotalHours
}

# Function to fetch work items using a saved query and add comments
function Fetch-WorkItemsAndAddMessage {
    try {
        # Make API request to execute the saved query
        $response = Invoke-RestMethod -Uri $queryURL -Method Get -Headers @{
            Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
            "Content-Type" = "application/json"
        }

        # Process the response and retrieve work item details
        if ($response.workItems -and $response.workItems.Length -gt 0) {
            foreach ($workItem in $response.workItems) {
                $workItemID = $workItem.id
                $workItemURL = $workItem.url

                # Fetch individual work item details
                $workItemDetails = Invoke-RestMethod -Uri $workItemURL -Headers @{
                    Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
                    "Content-Type" = "application/json"
                }

                Write-Output "Work Item Number: $workItemID - URL: $workItemURL"
                Write-Output ($workItemDetails | ConvertTo-Json)  # Output work item details

                # Calculate time elapsed since last change
                $lastChangedDate = [datetime]$workItemDetails.fields."System.ChangedDate"
                $currentTime = Get-Date
                $timeElapsed = Get-TimeDifferenceInHours -startTime $lastChangedDate -endTime $currentTime

                # Update message to be added
                $assignedUser = $workItemDetails.fields."System.AssignedTo.uniqueName"
                if ($timeElapsed -gt 20) {
                    if (-not [string]::IsNullOrWhiteSpace($assignedUser)) {
                        $updateText = "Please Update the board @$assignedUser"
                    } else {
                        $updateText = "Please assign a user to this work Item @[Hard coded username]"
                    }

                    # Add the message to the discussion of the work item
                    $messagePayload = @{
                        text = $updateText
                    }

                    # Add message to the work item comments
                    $addMessageResponse = Invoke-RestMethod -Uri "$workItemURL/comments?api-version=6.0-preview.3" -Method Post -Headers @{
                        Authorization = "Basic " + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$pat"))
                        "Content-Type" = "application/json"
                    } -Body ($messagePayload | ConvertTo-Json -Depth 10)

                    Write-Output "Response after adding message: $($addMessageResponse | ConvertTo-Json)"
                } else {
                    Write-Output "Work Item $workItemID is not older than 20 hours."
                }
            }
        } else {
            Write-Output "No work items found for the saved query or an error occurred while fetching data."
        }
    } catch {
        Write-Error $_.Exception.Message
    }
}

# Execute the function
Fetch-WorkItemsAndAddMessage
