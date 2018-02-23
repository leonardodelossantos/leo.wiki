If TextBox1.Text.Length <> 7 Then Label1.Text = "" : Exit Sub

        Dim s As String = TextBox1.Text
        Try
            Dim suma As Integer = 0
            Dim sem As String = "2987634" 'Semilla del algoritmo de encriptación.....
            For n = 0 To s.Length - 1
                Dim p As Integer = CInt(sem.Substring(n, 1)) * CInt(s.Substring(n, 1))
                If p > 10 Then p = p Mod 10
                suma += p
            Next
            Label1.Text = 10 - (suma Mod 10)
        Catch ex As Exception
            Label1.Text = ""
        End Try
