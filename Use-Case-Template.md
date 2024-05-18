<head></head><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; border: 0px solid rgb(227, 227, 227); box-sizing: border-box; font-size: 1.25em; font-weight: 600; margin: 1rem 0px 0.5rem; line-height: 1.6; color: rgb(236, 236, 236); caret-color: rgb(236, 236, 236); font-family: Söhne, ui-sans-serif, system-ui, -apple-system, &quot;Segoe UI&quot;, Roboto, Ubuntu, Cantarell, &quot;Noto Sans&quot;, sans-serif, &quot;Helvetica Neue&quot;, Arial, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;;">Use Case: Add Admin</h3>
Section | Details
-- | --
Actors | Admin
Description | The Admin adds a new administrator to the system.
Preconditions | Admin is authenticated and logged in.
Postconditions | New admin is added to the system database.
Basic Flow | 1. Admin selects "Add Admin" option.<br>2. Admin fills in required details.<br>3. Admin submits the form.<br>4. System validates and saves the new admin details.
Exception Flow | 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message.

<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">