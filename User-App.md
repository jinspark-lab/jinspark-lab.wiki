
# Description

Every users can include User App inside the service.

Each apps can be implemented with different service stacks. (MSA)


# Design

## UI/UX

### Access Pattern

1. Make Users to access the user app list when page is shown

Pros
- Consistent user experience with User Profile & Admin web page
- Fast Content loading after getting whole data from server

Cons
- Users need to wait for the content which they might not need to access
- When there is no content to show, it shows nothing

2. Make Users to access the user app by clicking box in the grid-listing

Pros
- User can easily access to the content they want. App can be reactive
- Can handle when contents is empty

Cons
- Inconsistent User experience for the entire web page (requires additional step to access the content)

### Result
 : For now, choose 1st approach which loads every content at once
