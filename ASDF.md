using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;

using DBModelCreateTool.Database;

namespace DBModelCreateTool
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void CreateButton_Click(object sender, EventArgs e)
        {
            List<string> tableList = new List<string>();

            tableList.Add("T_IST_LOG");
            tableList.Add("T_IST_TEMPLATE");
            tableList.Add("T_IST_TEMPLATE_HEADER");
            tableList.Add("T_IST_CONNECTION");

            foreach (string tableName in tableList)
            {
                StringBuilder source = new StringBuilder();

                string FilePath = System.IO.Directory.GetCurrentDirectory() + "\\Model";
                string FileName = tableName + ".vb";

                StringBuilder sql = new StringBuilder();
                sql.AppendLine(string.Format("SELECT * FROM USER_TAB_COLUMNS WHERE TABLE_NAME = '{0}'", tableName));

                DBAccess db = new DBAccess();

                db.Open();
                DataSet ds = db.GetDSBySQL(sql.ToString());
                db.Close();

                source.AppendLine(String.Format("Imports InvestigationScienceTool.Database.Model.Common"));
                source.AppendLine(String.Format("Namespace Database.Model"));
                source.AppendLine(String.Format("    Public Class {0}", tableName));
                source.AppendLine(String.Format("        Inherits Common.BaseModel"));
                source.AppendLine(String.Format(""));
                source.AppendLine(String.Format("        Public Sub New()"));
                foreach (DataTable dt in ds.Tables)
                {
                    foreach (DataRow dr in dt.Rows)
                    {
                        source.AppendLine(String.Format("            _{0} = New {0}()", dr["COLUMN_NAME"]));
                    }
                }
                source.AppendLine(String.Format("        End Sub"));
                source.AppendLine(String.Format(""));

                foreach (DataTable dt in ds.Tables)
                {
                    foreach (DataRow dr in dt.Rows)
                    {
                        source.AppendLine(String.Format("        Public ReadOnly _{0} As {0}", dr["COLUMN_NAME"]));
                        source.AppendLine(String.Format("        Public Class {0} : Implements IColumn", dr["COLUMN_NAME"]));
                        source.AppendLine(String.Format("            Private _Value As String"));
                        source.AppendLine(String.Format("            Public Property Value() As String"));
                        source.AppendLine(String.Format("                Get"));
                        source.AppendLine(String.Format("                    Return _Value"));
                        source.AppendLine(String.Format("                End Get"));
                        source.AppendLine(String.Format("                Set(ByVal value As String)"));
                        source.AppendLine(String.Format("                    _Value = value"));
                        source.AppendLine(String.Format("                End Set"));
                        source.AppendLine(String.Format("            End Property"));
                        source.AppendLine(String.Format("            Public Const LENGTH As Integer = {0}", dr["DATA_LENGTH"]));
                        source.AppendLine(String.Format("            Public Const TYPE As String = \"{0}\"", dr["DATA_TYPE"]));
                        source.AppendLine(String.Format("            Public Const NOTNULL As Boolean = {0}", Convert.ToString(dr["NULLABLE"]) == "N" ? "True" : "False"));
                        //source.AppendLine(String.Format("            Public Const ISKEY As Boolean = {0}", dr["COLUMN_NAME"]));
                        source.AppendLine(String.Format("        End Class"));
                        source.AppendLine(String.Format(""));
                    }
                }
                source.AppendLine(String.Format("    End Class"));
                source.AppendLine(String.Format("End Namespace"));
                var enc = System.Text.Encoding.GetEncoding("shift_jis");
                System.IO.File.WriteAllText(FilePath + "\\" + FileName, source.ToString(), enc);
            }

            foreach (string tableName in tableList)
            {
                StringBuilder source = new StringBuilder();

                string FilePath = System.IO.Directory.GetCurrentDirectory() + "\\Adapter";
                string FileName = tableName + ".vb";

                StringBuilder sql = new StringBuilder();
                sql.AppendLine(string.Format("SELECT * FROM USER_TAB_COLUMNS WHERE TABLE_NAME = '{0}'", tableName));

                DBAccess db = new DBAccess();

                db.Open();
                DataSet ds = db.GetDSBySQL(sql.ToString());
                db.Close();

                source.AppendLine(string.Format("Namespace Database.Adapter"));
                source.AppendLine(string.Format("    Public Class {0}", tableName));
                source.AppendLine(string.Format("        Public Shared Function GetModelList(ByVal db As DBAccess, ByVal whereStr As String) As List(Of Model.{0})", tableName));
                source.AppendLine(string.Format("            Dim rtn = New List(Of Model.{0})()", tableName));
                source.AppendLine(string.Format(""));
                source.AppendLine(string.Format("            Dim ds = db.GetDSByTableNameAndWhere(\"{0}\", whereStr)", tableName));
                source.AppendLine(string.Format(""));
                source.AppendLine(string.Format("            For Each dt As DataTable In ds.Tables"));
                source.AppendLine(string.Format("                For Each row As DataRow In dt.Rows"));
                source.AppendLine(string.Format("                    Dim model = New Model.{0}()", tableName));
                source.AppendLine(string.Format(""));
                foreach (DataTable dt in ds.Tables)
                {
                    foreach (DataRow dr in dt.Rows)
                    {
                        source.AppendLine(string.Format("                    model._{0}.Value = Convert.ToString(row(\"{0}\"))", dr["COLUMN_NAME"]));
                    }
                }
                source.AppendLine(string.Format(""));
                source.AppendLine(string.Format("                    rtn.Add(model)"));
                source.AppendLine(string.Format("                Next"));
                source.AppendLine(string.Format("            Next"));
                source.AppendLine(string.Format(""));
                source.AppendLine(string.Format("            Return rtn"));
                source.AppendLine(string.Format("        End Function"));
                source.AppendLine(string.Format("    End Class"));
                source.AppendLine(string.Format("End Namespace"));
                var enc = System.Text.Encoding.GetEncoding("shift_jis");
                System.IO.File.WriteAllText(FilePath + "\\" + FileName, source.ToString(), enc);
            }

            MessageBox.Show("出力が完了しました");
        }
    }
}
