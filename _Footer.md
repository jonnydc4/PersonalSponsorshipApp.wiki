# Components
## ListDetailFrame.js
ListDetailFrame is a React functional component designed for rendering a two-pane layout. It is primarily used to display a list of items alongside their detailed information, making it ideal for interfaces where selecting an item from a list updates and shows details in an adjacent pane.

Props:

renderList (React Node): The component or element to be rendered in the list pane. This can be a list of items, options, or any iterable content.
renderDetail (React Node): The content to be rendered in the detail pane, typically showing information related to the item selected from the renderList.
Usage:
The component is used in applications where a list-detail interaction pattern is necessary. It separates content into a list view and a detail view, without internal state management, allowing for flexibility in content and behavior.

## NavBar.js
A React component for displaying a navigation bar in a web application. It includes a logo and a set of navigation items. The navigation items are defined as an array of objects, each containing a label and a URL path. The NavBar component uses the Logo and NavItems components for rendering, with styling controlled by NavBar.css. It is typically used as a part of the main layout of an application, providing users with intuitive access to various sections like Home, Jobs, and Account.

## NavItems.js
A React component for rendering a list of navigation links. It accepts an items prop, an array of objects with urlPath and label properties, to generate clickable links using the Link component from react-router-dom. Styled with NavItems.css, each link is rendered within a nav-items-container div, making it suitable for use in navigation bars, menus, or any other part of the application that requires link-based navigation.

## PageContainer.js
A layout component in React, PageContainer provides a consistent structure for pages in a web application. It wraps the page content with a page-container class and includes the NavBar component for consistent navigation. The component accepts children as a prop, allowing for dynamic rendering of page-specific content within the layout. Styled using PageContainer.css, it ensures a uniform look and feel across different pages while maintaining flexibility in content presentation.

## JobListItem.js
A React component for rendering an individual job item in a list. It takes a job object with title and description properties, a selected boolean to indicate the current selection status, and an onClick function for handling click events. Styled using JobListItem.css, the component dynamically applies the selected class for visual distinction of the active item. It's typically used as part of a larger job listing interface, providing an interactive and informative display of each job.

## JobList.js
A React component for displaying a list of job postings. It uses the JobListItem component to render each job in the jobs array prop. The component includes a button to trigger the creation of new jobs and handles job selection with onJobClick. Each job item in the list can be selected, indicated by the selectedJobId prop. The JobsList component is ideal for use in job management interfaces, offering both display and interaction capabilities for job listings.

Sophie was here
![rick](https://github.com/jonnydc4/PersonalSponsorshipApp/assets/92762025/ee801eeb-972d-4114-8832-6ab113b54f64)
so was Morgan
