# Overview

This documentation covers the functionality and scenarios tested for a scheduled AWS Lambda function. The Lambda processes files dropped by a client or partner into an evaluation folder in an S3 bucket. The function connects to an Oracle database to determine the correct destination path for each file and performs actions based on various conditions.

## Lambda Function Process

The Lambda function is triggered on a schedule and performs the following operations:

### File Detection
- Detects files dropped into a specific evaluation folder in an S3 bucket.

### Database Query
- Connects to an Oracle database using credentials stored in environment variables.
- Retrieves the correct file path based on the `attachment_name` (i.e., the filename) from a specified database table.

### File Transfer
- Transfers the file to the correct location in the S3 bucket as determined by the database query.

### Notification
- Sends email notifications detailing the actions taken or any issues encountered during the process.

## Scenarios Tested in DEV Environment

### No File Path Found in the Database
- **Description**: If the database query returns no path for a file, the Lambda function collects the filenames and sends a notification listing all files without a path.
- **Expected Behavior**:
  - Files are not transferred.
  - An email notification is sent with a list of all files without a path.

### Multiple Paths Found
- **Description**: If the database query returns multiple paths for a single file, the function skips processing that file, collects the filename, and sends a notification.
- **Expected Behavior**:
  - The file remains in the evaluation folder.
  - An email notification is sent with a list of all files with multiple paths.

### Files are Identical
- **Description**: If a file in the evaluation folder is identical to a file in the destination location (determined by byte-by-byte comparison), the function deletes the file from the evaluation folder.
- **Expected Behavior**:
  - The file is deleted from the evaluation folder.
  - No file is moved.
  - An email notification is sent indicating the deletion of identical files.

### Files are Not Identical
- **Description**: If a file in the evaluation folder differs from a file in the destination location, the function collects the filename and sends a notification for manual review.
- **Expected Behavior**:
  - The file remains in the evaluation folder.
  - An email notification is sent with a list of all files that require manual review due to content differences.

### File Path Found and File Not in Destination
- **Description**: If the database query returns a path and the file does not exist in the destination, the function transfers the file to the correct location, deletes the file from the evaluation folder, and sends a notification with a list of files moved.
- **Expected Behavior**:
  - The file is moved to the correct location.
  - The file is deleted from the evaluation folder.
  - An email notification is sent with a list of all successfully moved files.

## How to Test

To test the Lambda function, follow these steps:

1. **Drop Test Files into the Evaluation Folder**:
   - Place test files into the evaluation folder of the designated S3 bucket.

2. **Observe Lambda Execution**:
   - The Lambda function will automatically trigger based on its schedule and process the files according to the scenarios outlined.

3. **Review Email Notifications**:
   - After the Lambda function completes, check your email for notifications that detail the actions taken or issues encountered with the files.

4. **Verify File Movements**:
   - Check the S3 bucket to verify that files have been moved correctly or deleted based on the scenario.

5. **Database Verification**:
   - Ensure that the Oracle database returns the expected results for each test file to confirm the correct path is retrieved.

## Oracle SQL Queries

The following SQL query is used by the Lambda function to retrieve the correct path for a file:

```sql
SELECT file_path
FROM my_table
WHERE attachment_name = :attachment_name;