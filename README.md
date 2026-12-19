[![My GNOME Extensions](https://img.shields.io/badge/My_other_GNOME_Extensions-grey?style=for-the-badge&logo=gnome&logoColor=white)](#)
[![Extension 1](https://img.shields.io/badge/-Gotify_notifications-blue?style=for-the-badge&logo=gnome&logoColor=white&labelColor=555555)](https://github.com/dodog/gotify-notifications)
[![Extension 2](https://img.shields.io/badge/-Power_menu-orange?style=for-the-badge&logo=gnome&logoColor=white&labelColor=555555)](https://github.com/dodog/power-menu)
[![Extension 3](https://img.shields.io/badge/-Vertigrid-green?style=for-the-badge&logo=gnome&logoColor=white&labelColor=555555)](https://github.com/dodog/vertigrid)



# VERTIgrid

**A vertical app grid for GNOME Shell with category grouping, navigation, and drag-and-drop support.**

<img width="64" height="64" alt="vertigrid-logo" src="https://github.com/user-attachments/assets/33f8ed35-3e39-4f06-8457-b21fc2eaadc1" align="left"/>

**VertiGrid** is a GNOME Shell extension that replaces the default horizontal app grid menu with a vertical app menu in the overview. It adds category grouping, navigation, smooth scrolling, workspace visibility control, and layout customization for a cleaner overview experience.

* * *
![Vertical layout focus mode](assets/vertigrid-background.png)

## ✨ Features

### 🚀 Category-Based App Organization
- **Vertical app grid menu in GNOME Shell overview**

- **Smart Categorization**: Automatically groups apps by their desktop file categories (Development, Office, Graphics, Games, etc.)
    
- **Custom Categories**: Create, edit, enable/disable, and merge categories through the intuitive settings interface
    
- **Category Navigation**: Navigate between categories with the built-in category navigation bar
    
- **Drag-and-Drop**: Rearrange apps within categories and assign apps to different categories by dragging them between category headings

- **Hide apps**: Hide unnecessary apps to get rid of the clutter

### 🎨 Layout & Appearance

- **Vertical App Grid**: Apps are displayed in a scrollable vertical grid instead of GNOME's traditional horizontal paging
    
- **Flexible Columns**: Adjust the number of columns from to suit your screen size and preference
    
- **Customisable Icon Size**, Adjustable Icon Spacing
    
- **Category Label Size**: Customise the font size of category navigation labels
  
- **Smooth Scrolling**: Enjoy animated scrolling through the app grid
    
- **Workspace Bar Toggle**: Option to show or hide workspace thumbnails at the top of the Overview (gives more space to the app grid when hidden)
  
- **Clip long labels toggle**: Option to clip or show full icon labels

- **Show navigation toggle**: Option to always show category navigation

- **Show blurred background**: Option to show blurred background in app grid
    

### ⚙️ Sorting Options

- **App Sorting**: Choose between Most Used or Alphabetical order
    
- **Favorites Sorting**: Display favorites as in the Dash, by Most Used, or Alphabetically
    
- **Custom Order**: Set custom sort order for categories
    

   

* * *

## 🖥️ Screenshots

### VertiGrid layout with categories
[![Vertical layout with categories](assets/vertigrid-navigation.png)](https://github.com/user-attachments/assets/1a23ba1f-9945-4168-b836-6e72542beaae)

<details>
<summary>Click to view more screenshots</summary>
<br>

### VertiGrid with workspaces
![Vertical layout with workspaces](assets/vertigrid_workspaces.png)
### Settings
![Settings](assets/vertigrid-settings-v2.png)

</details>



* * *

## 📦 Installation

### Method 1: Available on extensions.gnome.org (Recommended)
Install **VertiGrid** from [extensions.gnome.org](https://extensions.gnome.org/extension/10530/vertigrid/)

 <a href="https://extensions.gnome.org/extension/10530/vertigrid/" target="_blank"><img alt="Get it on GNOME Extensions" width="228" src="assets/get-it-on-ego.svg?sanitize=true"></img></a>
     


### Method 2: One-line installer
Copy and paste the install command into terminal:
```bash
curl -fsSL https://raw.githubusercontent.com/dodog/vertigrid/main/get.sh | bash
```


### Method 3: Manual Installation
```bash
# 1.  Clone the repository:
git clone https://github.com/dodog/vertigrid.git

# 2.  Copy the extension to your GNOME Shell extensions directory:
cp -r vertigrid/src ~/.local/share/gnome-shell/extensions/vertigrid@dodog.github.com/

# 3. Compile schemas
glib-compile-schemas ~/.local/share/gnome-shell/extensions/vertigrid@dodog.github.com/schemas/   

# 4.  Log out and login in back.
   
# 5.  Enable the extension:
gnome-extensions enable vertigrid@dodog.github.com
```
* * *

## 🛠️ Configuration

Access the preferences dialog from the Extensions app


## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

### Development Guidelines

*   Follow GNOME extension best practices
    
*   Test on multiple GNOME Shell versions
    



* * *

## 📝 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](https://license/) file for details.

* * *

## 🙏 Acknowledgments

- GNOME Shell extensions documentation and community
    
- Thanks to [@lublst](https://github.com/lublst), [@adinlead](https://github.com/adinlead) and contributors and testers
    

* * *

## 🐛 Issues

Found a bug or have a feature request? Please [open an issue](https://github.com/dodog/vertigrid/issues) on GitHub.

* * *

**Made with ❤️ for the GNOME community**

