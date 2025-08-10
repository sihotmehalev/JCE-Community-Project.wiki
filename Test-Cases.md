| Test ID | Test Description | Pre Condition | Test Steps | Test Data (Inputs) | Expected Results | Actual Result | Pass / Fail |
|---------|------------------|---------------|------------|--------------------|------------------|---------------|-------------|
| TC01 | Match Volunteer to Requester | 1. Both registered<br>2. Volunteer approved<br>3. Admin logged in | 1. Admin views open requests<br>2. Admin accepts the match | Requester ID, Volunteer ID | Match approved and notifications sent |  |  |
| TC02 | Post Event Announcement | Admin logged in | 1. Navigate to event panel<br>2. Fill event form<br>3. Submit | Event title, description, date, photos | Event visible to users |  |  |
| TC03 | View Volunteer Info by Requester | 1. Volunteer registered<br>2. Requester registered | 1. Open requester dashboard<br>2. View volunteer info | None | Volunteer info displayed |  |  |
| TC04 | Volunteer accepts a match | 1. Volunteer logged in<br>2. Match is initiated by a Requester<br>3. Match is approved by admin | 1. View available request<br>2. Click accept | Request ID | Request assigned to volunteer |  |  |
| TC05 | Track conversation status | Match exists | 1. Volunteer updates session status | Status update | Session status updated in database |  |  |
| TC06 | Modify registration form fields | Admin logged in | 1. Admin navigates to edit form panel<br>2. Admin edits form fields | New field data | Form fields updated successfully |  |  |
| TC07 | Filter volunteers by requester preference | Requester logged in | 1. Apply preference filters | Filter criteria | Filtered requests displayed |  |  |
| TC08 | Notify Requester about match | New match confirmed by both admin and the volunteer | 1. System sends notification | None | Requester receives notification |  |  |
| TC09 | Admin posts event with missing title | Admin is logged in | 1. Open event form<br>2. Leave title empty<br>3. Submit | Title: (empty) | Error: “Title is required.” |  |  |
| TC10 | Admin tries to delete must have fields | Admin is logged in | 1. Admin navigates to edit form panel<br>2. Admin deletes must have fields |  | Error: “Cannot delete these fields” |  |  |
| TC11 | Volunteer tries to access admin dashboard | Volunteer is logged in | 1. Manually change URL to /admin-dashboard | URL: /admin-dashboard | Error: “Access denied” |  |  |
| TC12 | Admin tries to post an event in the past | Admin is logged in | 1. Navigate to event panel<br>2. Enter past date<br>3. Submit | Date: "2023-01-01" | Error: “Event date cannot be in the past.” |  |  |
