To make gc "text" execute git commit -m "text", standard PowerShell aliases will not work because they only map one word to another and cannot accept arguments. Instead, you must create a custom PowerShell function and map your alias to that function.
Additionally, by default, gc is already built into Windows as a shortcut for Get-Content. Your custom function must explicitly overwrite it.

## Step 1: Open Your PowerShell Profile
Your profile is a script that runs automatically every time you open PowerShell. Open it in Notepad by running:

`notepad $PROFILE`

Note: If Notepad asks to create a new file, click Yes.
## Step 2: Add the Custom Function and Alias
Copy and paste the following code block into the Notepad window:

```
function Git-CommitShort {
param(
[Parameter(Mandatory=$true, Position=0)]
[string]$Message
)
git commit -m $Message
}
# Overwrite the built-in 'gc' alias to point to your new function
Set-Alias -Name gc -Value Git-CommitShort -Option Force
```

## Step 3: Save and Reload

1. Save the file in Notepad (Ctrl + S) and close it.
2. Reload your profile in your current PowerShell window to apply the changes instantly:

`& $PROFILE`


## Step 4: Test Your New Shortcut
You can now use your punchy git shortcut just like you wanted:

`gc "your commit message here"`

------------------------------
## ⚠️ Troubleshooting Execution Errors
If you see an error saying “running scripts is disabled on this system” when reloading your profile, your Windows security settings are blocking it. You can easily fix this by running this command once as an Administrator:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

Would you like to add more shortcuts to your profile, such as quick commands for git push, checkout, or status? I can give you a clean list of functions to drop right into that same file.

