Imports System.Data.SQLite
Imports System.Configuration
Imports System.Reflection
Imports System.Text

Imports ISTool.Database.Common.Model

Namespace Database.SQLite
    Public Class DBAccess
        Private _CONNECT_STR As String
        Private _CONNECTION As SQLiteConnection
        Private _TRANSACTION As SQLiteTransaction

        Public Status As Integer

        Public Sub New()
            _CONNECT_STR = "LocalLogDB.db"
            _CONNECTION = New SQLiteConnection("Data Source=" + _CONNECT_STR)
        End Sub

        Public Sub Open()
            _CONNECTION.Open()
        End Sub
        Public Sub Close()
            _CONNECTION.Close()
            Try
                _CONNECTION.Close()
                Status = 0
            Catch ex As SQLiteException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub BeginTransaction()
            Try
                _TRANSACTION = _CONNECTION.BeginTransaction(IsolationLevel.ReadCommitted)
            Catch ex As SQLiteException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub Commit()
            Try
                _TRANSACTION.Commit()
            Catch ex As SQLiteException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Sub Rollback()
            Try
                _TRANSACTION.Rollback()
            Catch ex As SQLiteException
                Status = -1
            Catch ex As Exception
                Status = -9
            End Try
        End Sub
        Public Function GetDSBySQL(ByVal sql As String) As DataSet
            Dim cmd As SQLiteCommand = New SQLiteCommand(sql, _CONNECTION)
            Dim oda As SQLiteDataAdapter = New SQLiteDataAdapter(cmd)
            Dim ds As DataSet = New DataSet()
            oda.Fill(ds)
            Return ds
        End Function
        Public Function ExecuteSQL(ByVal sql As String) As Integer
            Dim cmd As SQLiteCommand = New SQLiteCommand(sql, _CONNECTION)
            Return cmd.ExecuteNonQuery()
        End Function

        Public Function GetDSByTableNameAndWhere(ByVal tableName As String, ByVal whereStr As String) As DataSet
            Dim sql As String
            sql = CreateSelectSQL(tableName, whereStr)

            Dim cmd As SQLiteCommand = New SQLiteCommand(sql, _CONNECTION)
            Dim oda As SQLiteDataAdapter = New SQLiteDataAdapter(cmd)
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

        Public Sub SaveModel(ByRef model As BaseModel, Optional ByVal withOpenAndTrans As Boolean = True)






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

        Public Sub SaveModelList(ByRef modelList As List(Of BaseModel), Optional ByVal withOpenAndTrans As Boolean = True)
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

        Private Function CreateInsertSql(ByRef model As BaseModel) As String
            Dim NameList = New List(Of String)()
            Dim ValueList = New List(Of String)()
            Dim sql = New StringBuilder()

            Dim t As Type = model.GetType()
            Dim fields = t.GetFields()
            For Each field In fields
                Dim obj = field.GetValue(model)
                If (TypeOf (obj) Is IColumn And obj.value <> String.Empty And Not obj.value Is Nothing) Then
                    NameList.Add(field.FieldType.Name)
                    If obj.TYPE = "TEXT" Then
                        ValueList.Add("'" + obj.Value.ToString().Replace("'", "''") + "'")
                    ElseIf obj.TYPE = "INTEGER" Then
                        ValueList.Add("" + obj.Value + "")
                    End If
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

        Private Function CreateUpdateSql(ByRef model As BaseModel) As String
            Dim NameList = New List(Of String)()
            Dim ValueList = New List(Of String)()
            Dim sql = New StringBuilder()

            Dim t As Type = model.GetType()
            Dim fields = t.GetFields()
            For Each field In fields
                Dim obj = field.GetValue(model)
                If (TypeOf (obj) Is IColumn) And obj.value <> String.Empty And Not obj.value Is Nothing Then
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


Imports ISTool.Database.Common.Model
Namespace Database.SQLite.Model
    Public Class T_IST_TEMPLATE
        Inherits BaseModel

        Public Sub New()
            _INS_DATE = New INS_DATE()
            _UPD_DATE = New UPD_DATE()
            _TEMPLATE_NO = New TEMPLATE_NO()
            _TEMPLATE_NAME = New TEMPLATE_NAME()
            _TEMPLATE_TEXT = New TEMPLATE_TEXT()
            _USE_COUNT = New USE_COUNT()
        End Sub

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
            Public Const TYPE As String = "TEXT"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _UPD_DATE As UPD_DATE
        Public Class UPD_DATE : Implements IColumn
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
            Public Const TYPE As String = "TEXT"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _TEMPLATE_NO As TEMPLATE_NO
        Public Class TEMPLATE_NO : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 6
            Public Const TYPE As String = "TEXT"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _TEMPLATE_NAME As TEMPLATE_NAME
        Public Class TEMPLATE_NAME : Implements IColumn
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
            Public Const TYPE As String = "TEXT"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _TEMPLATE_TEXT As TEMPLATE_TEXT
        Public Class TEMPLATE_TEXT : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 4000
            Public Const TYPE As String = "TEXT"
            Public Const NOTNULL As Boolean = True
        End Class

        Public ReadOnly _USE_COUNT As USE_COUNT
        Public Class USE_COUNT : Implements IColumn
            Private _Value As String
            Public Property Value() As String
                Get
                    Return _Value
                End Get
                Set(ByVal value As String)
                    _Value = value
                End Set
            End Property
            Public Const LENGTH As Integer = 1
            Public Const TYPE As String = "INTEGER"
            Public Const NOTNULL As Boolean = True
        End Class
    End Class
End Namespace

Namespace Database.SQLite.Adapter
    Public Class T_IST_TEMPLATE
        Public Shared Function GetModelList(ByVal db As DBAccess, ByVal whereStr As String) As List(Of Model.T_IST_TEMPLATE)
            Dim rtn = New List(Of Model.T_IST_TEMPLATE)()

            Dim ds = db.GetDSByTableNameAndWhere("T_IST_TEMPLATE", whereStr)

            For Each dt As DataTable In ds.Tables
                For Each row As DataRow In dt.Rows
                    Dim model = New Model.T_IST_TEMPLATE()

                    model._INS_DATE.Value = Convert.ToString(row("INS_DATE"))
                    model._UPD_DATE.Value = Convert.ToString(row("UPD_DATE"))
                    model._TEMPLATE_NO.Value = Convert.ToString(row("TEMPLATE_NO"))
                    model._TEMPLATE_NAME.Value = Convert.ToString(row("TEMPLATE_NAME"))
                    model._TEMPLATE_TEXT.Value = Convert.ToString(row("TEMPLATE_TEXT"))
                    model._USE_COUNT.Value = Convert.ToString(row("USE_COUNT"))

                    rtn.Add(model)
                Next
            Next

            Return rtn
        End Function
    End Class
End Namespace
