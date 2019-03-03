https://docs.microsoft.com/zh-tw/aspnet/core/tutorials/razor-pages/razor-pages-start?view=aspnetcore-2.2&tabs=visual-studio-mac

**開始使用**
從終端機中，執行下列命令：
console:
~$ dotnet new webapp -o RazorPagesMovie
~$ cd RazorPagesMovie

上述命令使用 .NET Core CLI 來建立 Razor Pages 專案。

開啟專案
從 Visual Studio 中，選取 [檔案] > [開啟]，然後選取 RazorPagesMovie.csproj 檔案。

選取 [執行] > [啟動但不偵錯] 來啟動應用程式。 Visual Studio 會啟動 Kestrel啟動瀏覽器，然後巡覽至 http://localhost:5001

在應用程式的首頁上，選取 [接受] 同意追蹤。
此應用程式不會追蹤個人資訊，但專案範本會包含同意功能，以防您需要同意才符合歐盟的一般資料保護規定 (GDPR)。

檢查專案檔
以下概要說明主要專案資料夾和檔案，您將在稍後的教學課程中使用這些資料夾和檔案。
Pages 資料夾

包含 Razor 頁面和支援檔案。 每個 Razor 頁面都是一組檔案：
.cshtml 檔案，其中包含 C# 程式碼的 HTML 標記 (使用 Razor 語法)。
.cshtml.cs 檔案，其中包含處理頁面事件的 C# 程式碼。
支援檔案的名稱以底線開頭。 例如，_Layout.cshtml 檔案會設定所有頁面通用的 UI 元素。 此檔案會設定頁面頂端的導覽功能表和頁面底部的著作權標示。 如需詳細資訊，請參閱ASP.NET Core 中的配置。
wwwroot 資料夾

包含靜態檔案，例如 HTML 檔案、JavaScript 檔案和 CSS 檔案。 如需詳細資訊，請參閱ASP.NET Core 中的靜態檔案。
appSettings.json

包含組態資料，例如連接字串。 如需詳細資訊，請參閱ASP.NET Core 的設定。
Program.cs

包含程式的進入點。 如需詳細資訊，請參閱ASP.NET Core Web 主機。
Startup.cs

包含設定應用程式行為的程式碼，例如是否需要同意使用 Cookie。 如需詳細資訊，請參閱ASP.NET Core 中的應用程式啟動。

**新增模型**
接著，我們可以將模型新增至