# Home

## Add a new logo
In order to add a new logo, please follow theses instructions :

1. Edit the [`data.json` file](https://github.com/BdEINSALyon/logos-bde/blob/master/data.json)
2. If your logo doesn't belong to an existing team, you need to "create" one.
    - The teams will be displayed in order of appearance in the JSON file.
    - The `folder` key should match the folder at project root.
    - The `name` key will be displayed on the generated page.
    - The `direction` may be one of `horizontal` or `vertical`. It sets the orientation of the groups of logos for this team.
    - The `images` must be a list of objects : 
        - `name` displays the name, "PNG" or "SVG" for example
        - The `direction` may be one of `horizontal` or `vertical`. It sets the orientation of the logos for this group. We advise a vertical stack for wide logos and horizontal for high logos.
        - The `pics` must be a list containing the logo names as they appear in the team folder. The logos will be displayed in order of appearance.
3. Remember to create the folder if you created the team and upload your logo in the folder.