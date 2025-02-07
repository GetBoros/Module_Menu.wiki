Welcome to the Module_Menu wiki!

# FIRST STEPS:
   - Move content folder to your project content folder
   - Move Source folder to your project source folder


# EXAMPLE AT .uproject
![image](https://github.com/user-attachments/assets/c8fb20f0-fdc5-4718-8c3c-ab8af86e8f5a)
                {
			"Name": "Module_Menu",
			"Type": "Runtime",
			"LoadingPhase": "Default",
			"AdditionalDependencies": [
				"UMG",
				"Engine"
			]
		}


# EXAMPLE AT Your_Project_Name.Build.cs
![image](https://github.com/user-attachments/assets/34372b88-ff12-4ffd-8606-1bbc91fe43cd)

# If VS compile seccess:
   - Set project start map to L_Module_Menu
   - In WBP_Module_Menu set map to load while press on New Game button
