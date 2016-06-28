Imports System.Configuration
Imports System.Text

Namespace Database.Common
    Public Class SQLPlus

        Public FileName As String
        Public FilePath As String
        Private _CONNECT_STR As String

        Public Result As String


        Public Sub New()
            '' デフォルトのファイル名とファイルパスを指定
            FilePath = System.Environment.CurrentDirectory
            FileName = "temp.sql"
            Result = String.Empty

            Dim user As String = ConfigurationManager.AppSettings("DBUser")
            Dim passwd As String = ConfigurationManager.AppSettings("DBPassword")
            Dim ds As String = ConfigurationManager.AppSettings("DBDatasource")

            _CONNECT_STR = user & "/" & passwd & "@" & ds
        End Sub

        Public Function CreateScriptStr(ByVal list As List(Of ScriptInfo), Optional ByVal createDisconnectStr As Boolean = True) As String
            Dim strb As StringBuilder = New StringBuilder()
            strb.AppendLine("SET ECHO ON")
            strb.AppendLine("")

            Dim befUser As String = ConfigurationManager.AppSettings("DBUser")
            Dim befPasswd As String = ConfigurationManager.AppSettings("DBPassword")
            Dim befDs As String = ConfigurationManager.AppSettings("DBDatasource")

            For i = 0 To list.Count - 1
                Dim item = list(i)

                strb.AppendLine("---------------------------------------------")
                strb.AppendLine("-- " & item.ScriptName)
                strb.AppendLine("---------------------------------------------")

                If (befUser <> item.ConnectUserId And befPasswd <> item.ConnectPassword And befDs <> item.ConnectDatasource) And createDisconnectStr Then
                    strb.AppendLine("DISCONNECT")
                    strb.AppendLine("CONNECT " & item.ConnectUserId & "/" & item.ConnectPassword & "@" & item.ConnectDatasource)
                End If

                strb.AppendLine(item.ScriptSQL)
                strb.AppendLine("")

                befUser = item.ConnectUserId
                befPasswd = item.ConnectPassword
                befDs = item.ConnectDatasource
            Next

            strb.AppendLine("")
            strb.AppendLine("exit")

            Return strb.ToString()
        End Function

        Public Function CreateScriptStr(ByVal str As String)
            Dim strb As StringBuilder = New StringBuilder()
            strb.AppendLine("SET ECHO ON")
            strb.AppendLine("")
            strb.AppendLine(str)
            strb.AppendLine("")
            strb.AppendLine("exit")

            Return str.ToString()
        End Function

        Public Sub CreateTempSqlFile(ByVal str As String)
            Dim scriptStr = CreateScriptStr(str)
            Dim enc As System.Text.Encoding = System.Text.Encoding.GetEncoding("shift_jis")
            If Not System.IO.Directory.Exists(FilePath) Then
                System.IO.Directory.CreateDirectory(FilePath)
            End If
            System.IO.File.WriteAllText(FilePath & "\" & FileName, scriptStr, enc)
        End Sub
        Public Sub DeleteTempSqlFile()
            System.IO.File.Delete(FilePath & "\" & FileName)
        End Sub
        Public Sub ExecuteScript(ByVal str As String)
            CreateTempSqlFile(str)
            ExecuteScript()
            DeleteTempSqlFile()
        End Sub
        Public Sub ExecuteScript()
            'Processオブジェクトを作成
            Dim p As New System.Diagnostics.Process()

            'ComSpec(cmd.exe)のパスを取得して、FileNameプロパティに指定
            p.StartInfo.FileName = System.Environment.GetEnvironmentVariable("ComSpec")
            '出力を読み取れるようにする
            p.StartInfo.UseShellExecute = False
            p.StartInfo.RedirectStandardOutput = True
            p.StartInfo.RedirectStandardInput = False
            'ウィンドウを表示しないようにする
            p.StartInfo.CreateNoWindow = True
            p.StartInfo.CreateNoWindow = False
            'コマンドラインを指定（"/c"は実行後閉じるために必要）
            p.StartInfo.Arguments = "/c sqlplus " & _CONNECT_STR & " @""" & FilePath & "\" & FileName & """"

            '起動
            p.Start()

            '出力を読み取る
            Result = p.StandardOutput.ReadToEnd()

            'プロセス終了まで待機する
            'WaitForExitはReadToEndの後である必要がある
            '(親プロセス、子プロセスでブロック防止のため)
            p.WaitForExit()
            p.Close()
        End Sub

    End Class
End Namespace


