# Solving Access is denied despite using broadFileSystemAccess

UWP is killing me.....

I had to reinstall VisualStudio2017 after a computer crash. And now, my app that was working perfectly well before the crash refuses to work.


I've been using the broadFileSystemAccess capability in the Package Manifest, as per the instructions in the MS documentation:

 xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
 IgnorableNamespaces="rescap uap mp desktop4 iot2">
and

<Capabilities>
<rescap:Capability Name="broadFileSystemAccess" />
</Capabilities>
This worked no problem, but now I get an underlined rescap:Capability and the compile warning "The element 'Capabilities' in namespace 'http://schemas.microsoft.com/appx/manifest/foundation/windows10' has invalid child element 'Capability' in namespace .......

Since it's a warning, it compiles without a hickup. However, the application cannot access files (access denied) justa s if this manifest code wasn't there.

I'm holding back saying bad words.... anybody has any idea of what is causing this? It's a fresh VS2017 install.

Thanks!



asked Nov 28, 2018 at 11:41
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)'s user avatar
Francois Gagnon
37255 silver badges2525 bronze badges
did you install all the updates to VS after installing? – 
[jdweng](https://stackoverflow.com/users/5015238/jdweng)
 [CommentedNov 28, 2018 at 11:45](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93905956_53518621)
1
First of all, open settings -> privacy -> file system acces (something like that), and check if you'r hasn't somehow been denied that access. – 
[Mailosz](https://stackoverflow.com/users/8358269/mailosz)
 [CommentedNov 28, 2018 at 11:47](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93906043_53518621)
jdweng yes, i did. Mailosz the other apps on this computer access the file system without problem. (Including uwp apps) – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedNov 28, 2018 at 12:22](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93907291_53518621)
1
Ok. Deployed the application, right clicked on its logo, chose more and then "App Settings". In there there is a on/offfor File System. Switched this to "on" as it was "Off" by default and Bob's my uncle..... Could it be the fall 2018 update? How to turn this on programatically by default? – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedNov 28, 2018 at 15:56](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93915652_53518621)
2
@nam the way I resolved it temporarily is to right click on the application, choose More then AppSettings and in the AppsPermissions enable "FileSystem". Really cumbersome and frustrating. I'm really starting to give up on UWP, as many others are around. I can't understand why Microsoft insists on making simple things complicated or impossible. Good luck! – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedJun 3, 2019 at 1:58](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment99435955_53518621)
[Show 1 more comment](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#)
3 Answers
Sorted by:

Highest score (default)
10

Ok so heres some of my findings.

1. an app must not declare both broadFileSystemAccess and any of the other three file-system capabilities. (Pictures, documents, downloads)

source: https://social.msdn.microsoft.com/Forums/windowsapps/en-US/415d02da-eeb6-45b3-b6e2-946b124d14b0/broadfilesystemaccess-issue?forum=wpdevelop

2. This only works with the storageFile api NOT File.Exists etc api

source: https://learn.microsoft.com/en-gb/windows/uwp/packaging/app-capability-declarations

3. Make sure the fileAccess is enabled as with the other two answers:

source: https://stackoverflow.com/a/57703368/2987066

4. I also found that every time I started debugging (and the code had changed) I needed to turn that setting on and off again to get it to work

source: frustratingly debugging the application through trial and error

Thanks microsoft for your excellent development environment, it really shows how much developers love developing your apps as your store is really flourishing in comparison to your competitors... oh wait..

[Share](https://stackoverflow.com/a/58202369/14579783)
[Edit](https://stackoverflow.com/posts/58202369/edit)
Follow
[edited Oct 2, 2019 at 13:52](https://stackoverflow.com/posts/58202369/revisions)
answered Oct 2, 2019 at 13:17
[JKennedy](https://stackoverflow.com/users/2987066/jkennedy)'s user avatar
JKennedy
18.8k2121 gold badges127127 silver badges214214 bronze badges
[Add a comment](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#)
3

Thank you for reporting this issue. It's a known issue in 1809. The relevant team is working on it.

Clint Rutkas has replied on this thread: [No user-consent prompt on first run of broadFileSystemAccess-capable UWP app](https://wpdev.uservoice.com/forums/110705-universal-windows-platform/suggestions/35781934-no-user-consent-prompt-on-first-run-of-broadfilesy).

He suggested that we could use try/catch to catch this scenario:

try
{
    StorageFile storageFile = await StorageFile.GetFileFromPathAsync(@"E:\Foo");
}
catch (Exception)
{
    // prompt user for what action they should do then launch below
    // suggestion could be a message prompt
    await Launcher.LaunchUriAsync(new Uri("ms-settings:appsfeatures-app"));
}
[Share](https://stackoverflow.com/a/53533414/14579783)
[Edit](https://stackoverflow.com/posts/53533414/edit)
Follow
answered Nov 29, 2018 at 6:55
[Xie Steven](https://stackoverflow.com/users/6782612/xie-steven)'s user avatar
Xie Steven's user avatar
Xie Steven
8,63111 gold badge1010 silver badges2727 bronze badges
UWP developing engineer
[Xie Steven](https://stackoverflow.com/users/6782612/xie-steven)
8,63111 gold badge1010 silver badges2727 bronze badges
6
UWP forces developers to be disciplined and explicit in the way we use the file system, but when we do it according to the rules and to the published documentation to the t, or does not work. What's wrong with that picture? – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedNov 29, 2018 at 21:45 ](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93962671_53533414)
3
There is a reason why it was called a Disk Operating System back in the old days... it's kinda central to operating the machine.... – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedNov 29, 2018 at 21:47](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment93962723_53533414)
3
1 year on and still no fix. Thanks Microsoft – 
[JKennedy](https://stackoverflow.com/users/2987066/jkennedy)
 [CommentedOct 2, 2019 at 13:47](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment102783795_53533414)
[Add a comment](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#)
2

You also need to allow your app access to the file system in Settings. This a safety measure so the user of the machine acknowledges your app can have access outside the controlled access to files provided by the UWP app container it runs in.

![image](https://github.com/user-attachments/assets/4db17b2f-4be4-4bb5-936b-ddd93813fc91)

[Share](https://stackoverflow.com/a/57703368/14579783)
[Edit](https://stackoverflow.com/posts/57703368/edit)
Follow
answered Aug 29, 2019 at 5:12
[Zodman](https://stackoverflow.com/users/117797/zodman)'s user avatar
Zodman
4,03344 gold badges3535 silver badges4444 bronze badges
Hummm.... let's see this....Thanks. I still fail to see why Microsoft is locking everything up that way in UWP while WPF allow you to access files without a problem. If they do this for security and I was a hacker, I'd develop in WPF instead.... what's the point! They make everything unnecessarily complicated with UWP. The end-result, for example, in their VR environment where they enforce UWP: people develop using Steam instead of their own Mixed Reality environment. – 
[Francois Gagnon](https://stackoverflow.com/users/10297016/francois-gagnon)
 [CommentedAug 29, 2019 at 17:14 ](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment101871928_57703368)
UWP runs inside a container; a strictly controlled sandbox. WPF does not. Containers are much friendlier to the OS as they provide more protection to the user from rogue apps and enable advanced installation management scenarios (see MSIX). Unfortunately it places a little more demand on the developer. – 
[Zodman](https://stackoverflow.com/users/117797/zodman)
 [CommentedAug 30, 2019 at 3:40](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment101881627_57703368)
As for the hacker use case, yes you would use WPF over UWP. In the far future however, even your WPF will be packaged in an MSIX installation, which forces you into an MSIX app container. You will have the same issues with broad file access. – 
[Zodman](https://stackoverflow.com/users/117797/zodman)
 [CommentedAug 30, 2019 at 6:31](https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#comment101883897_57703368)

Url: https://stackoverflow.com/questions/53518621/access-is-denied-despite-using-broadfilesystemaccess/57703368#57703368