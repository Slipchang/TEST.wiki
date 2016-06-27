Welcome to the TEST wiki!
Imports InvestigationScienceTool.Database.Model.Common
Namespace Database.Model
    Public Class T_IST_CONNECTION
        Inherits Common.BaseModel

        Public Sub New()
            _CONNECTION_NO = New CONNECTION_NO()
            _USER_ID = New USER_ID()
            _PASSWORD = New PASSWORD()
            _DATA_SOURCE = New DATA_SOURCE()
            _INS_USER = New INS_USER()
            _INS_DATE = New INS_DATE()
        End Sub

        Public ReadOnly _CONNECTION_NO As CONNECTION_NO
        Public Class CONNECTION_NO : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 100
            Public Const TYPE As String = "VARCHAR2"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _USER_ID As USER_ID
        Public Class USER_ID : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 100
            Public Const TYPE As String = "VARCHAR2"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _PASSWORD As PASSWORD
        Public Class PASSWORD : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 100
            Public Const TYPE As String = "VARCHAR2"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _DATA_SOURCE As DATA_SOURCE
        Public Class DATA_SOURCE : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 100
            Public Const TYPE As String = "VARCHAR2"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _INS_USER As INS_USER
        Public Class INS_USER : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 100
            Public Const TYPE As String = "VARCHAR2"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _INS_DATE As INS_DATE
        Public Class INS_DATE : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 11
            Public Const TYPE As String = "TIMESTAMP(6)"
            Public Const NOTNULL As Boolean = True
        End Class

    End Class
End Namespace

Namespace Database.Adapter
    Public Class T_IST_CONNECTION
        Public Shared Function GetModelList(ByVal db As DBAccess, ByVal whereStr As String) As List(Of Model.T_IST_CONNECTION)
            Dim rtn = New List(Of Model.T_IST_CONNECTION)()

            Dim ds = db.GetDSByTableNameAndWhere("T_IST_CONNECTION", whereStr)

            For Each dt As DataTable In ds.Tables
                For Each row As DataRow In dt.Rows
                    Dim model = New Model.T_IST_CONNECTION()

                    model._CONNECTION_NO.Value = Convert.ToString(row("CONNECTION_NO"))
                    model._USER_ID.Value = Convert.ToString(row("USER_ID"))
                    model._PASSWORD.Value = Convert.ToString(row("PASSWORD"))
                    model._DATA_SOURCE.Value = Convert.ToString(row("DATA_SOURCE"))
                    model._INS_USER.Value = Convert.ToString(row("INS_USER"))
                    model._INS_DATE.Value = Convert.ToString(row("INS_DATE"))

                    rtn.Add(model)
                Next
            Next

            Return rtn
        End Function
    End Class
End Namespace


Imports System.Configuration
Imports System.Reflection
Imports System.Text
Namespace Database
    Public Class DBAccess
        Private _CONNECT_STR As String
        Private _CONNECTION As OracleConnection
        Private _TRANSACTION As OracleTransaction

        Public Status As Integer

        Public Sub New()
            Dim user As String = ConfigurationManager.AppSettings("DBUser")
            Dim passwd As String = ConfigurationManager.AppSettings("DBPassword")
            Dim ds As String = ConfigurationManager.AppSettings("DBDatasource")

            _CONNECT_STR = "User Id=" + user + "; " + "Password=" + passwd + "; " + "Data Source=" + ds
            _CONNECTION = New OracleConnection(_CONNECT_STR)
        End Sub

        Public Sub New(ByVal user, ByVal passwd, ByVal ds)
            _CONNECT_STR = "User Id=" + user + "; " + "Password=" + passwd + "; " + "Data Source=" + ds
            _CONNECTION = New OracleConnection(_CONNECT_STR)
        End Sub

        Public Sub Open()
            _CONNECTION.Open()
        End Sub
        Public Sub Close()
            _CONNECTION.Close()
            Try
                _CONNECTION.Close()
                Status = 0
            Catch ex As OracleException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub BeginTransaction()
            Try
                _TRANSACTION = _CONNECTION.BeginTransaction(IsolationLevel.ReadCommitted)
            Catch ex As OracleException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub Commit()
            Try
                _TRANSACTION.Commit()
            Catch ex As OracleException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub Rollback()
            Try
                _TRANSACTION.Rollback()
            Catch ex As OracleException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Function GetDSBySQL(ByVal sql As String) As DataSet
            Dim cmd As OracleCommand = New OracleCommand(sql, _CONNECTION)
            Dim oda As OracleDataAdapter = New OracleDataAdapter(cmd)
            Dim ds As DataSet = New DataSet()
            oda.Fill(ds)
            Return ds
        End Function
        Public Function ExecuteSQL(ByVal sql As String) As Integer
            Dim cmd As OracleCommand = New OracleCommand(sql.ToString(), _CONNECTION)
            Return cmd.ExecuteNonQuery()
        End Function

        Public Function GetDSByTableNameAndWhere(ByVal tableName As String, ByVal whereStr As String) As DataSet
            Dim sql As String
            sql = CreateSelectSQL(tableName, whereStr)

            Dim cmd As OracleCommand = New OracleCommand(sql, _CONNECTION)
            Dim oda As OracleDataAdapter = New OracleDataAdapter(cmd)
            Dim ds As DataSet = New DataSet()
            oda.Fill(ds)
            Return ds
        End Function

        Private Function CreateSelectSQL(ByVal tablename As String, ByVal whereStr As String) As String
            Dim rtn = New StringBuilder()

            rtn.AppendLine(String.Format("SELECT *"))
            rtn.AppendLine(String.Format("FROM {0}", tablename))

            If Not whereStr Is Nothing And whereStr <> String.Empty Then
                rtn.AppendLine(String.Format("WHERE "))
                rtn.AppendLine(String.Format(whereStr))
            End If

            Return rtn.ToString()
        End Function

        Public Sub SaveModel(ByRef model As Database.Model.Common.BaseModel, Optional ByVal withOpenAndTrans As Boolean = True)
            '' 保存対象対象のテーブルモデルのキーがー既にDBに存在しない場合、Insert
            Dim sql As String
            If True Then
                sql = CreateInsertSql(model)
            Else
                sql = CreateUpdateSql(model)
            End If

            If withOpenAndTrans Then
                '' DB接続
                Me.Open()

                '' トランザクションの開始
                Me.BeginTransaction()
            End If

            '' SQL実行
            Me.ExecuteSQL(sql)

            If withOpenAndTrans Then
                '' コミット
                Me.Commit()

                '' DB切断
                Me.Close()
            End If
        End Sub

        Public Sub SaveModelList(ByRef modelList As List(Of Database.Model.Common.BaseModel), Optional ByVal withOpenAndTrans As Boolean = True)
            If withOpenAndTrans Then
                '' DB接続
                Me.Open()

                '' トランザクションの開始
                Me.BeginTransaction()
            End If

            For Each mdl In modelList
                SaveModel(mdl, False)
            Next

            If withOpenAndTrans Then
                '' コミット
                Me.Commit()

                '' DB切断
                Me.Close()
            End If
        End Sub

        Public Function GetSeq(ByVal seqName As String, ByVal numOfDig As Integer, Optional ByVal withOpen As Boolean = True) As String
            Dim sql = "SELECT LPAD( " + seqName + ".nextval, " + numOfDig.ToString() + ", '0') AS NVAL FROM DUAL"

            If withOpen Then
                Me.Open()
            End If
            Dim ds = Me.GetDSBySQL(sql)
            If withOpen Then
                Me.Close()
            End If
            Dim rtn = Convert.ToString(ds.Tables(0).Rows(0)("NVAL"))
            Return rtn
        End Function

        Private Function CreateInsertSql(ByRef model As Database.Model.Common.BaseModel) As String
            Dim NameList = New List(Of String)()
            Dim ValueList = New List(Of String)()
            Dim sql = New StringBuilder()

            Dim t As Type = model.GetType()
            Dim fields = t.GetFields()
            For Each field In fields
                Dim obj = field.GetValue(model)
                If (TypeOf (obj) Is Database.Model.Common.IColumn And obj.value <> String.Empty And Not obj.value Is Nothing) Then
                    NameList.Add(field.FieldType.Name)
                    ValueList.Add("q'#" + obj.Value + "#'")

                End If
            Next

            sql.Append("INSERT INTO " + model.GetType().Name + " (")
            sql.Append(String.Join(",", NameList.ToArray()))
            sql.Append(") VALUES (")
            sql.Append(String.Join(",", ValueList.ToArray()))
            sql.Append(")")

            Console.WriteLine(sql.ToString())

            Return sql.ToString()
        End Function

        Private Function CreateUpdateSql(ByRef model As Database.Model.Common.BaseModel) As String
            Dim NameList = New List(Of String)()
            Dim ValueList = New List(Of String)()
            Dim sql = New StringBuilder()

            Dim t As Type = model.GetType()
            Dim fields = t.GetFields()
            For Each field In fields
                Dim obj = field.GetValue(model)
                If (TypeOf (obj) Is Database.Model.Common.IColumn) And obj.value <> String.Empty And Not obj.value Is Nothing Then
                    NameList.Add(field.FieldType.Name)
                    ValueList.Add("'" + obj.Value + "'")
                End If
            Next

            sql.Append("INSERT INTO " + model.GetType().Name + " (")
            sql.Append(String.Join(",", NameList.ToArray()))
            sql.Append(") VALUES (")
            sql.Append(String.Join(",", ValueList.ToArray()))
            sql.Append(")")

            Console.WriteLine(sql.ToString())

            Return sql.ToString()
        End Function
    End Class
End Namespace


Imports System.Configuration
Imports System.Text

Namespace Database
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


