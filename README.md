package praktekpbo2;


import java.sql.Connection;
import java.sql.Statement;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class dbCRUD {

   
    public boolean cekPrimaryKey(String kode) {
        String sql = "SELECT kode_dvd FROM dvd WHERE kode_dvd = ?";

        try {
            Connection conn = koneksi.getKoneksi();
            PreparedStatement ps = conn.prepareStatement(sql);

            ps.setString(1, kode);

            ResultSet rs = ps.executeQuery();

            boolean ditemukan = rs.next();

            rs.close();
            ps.close();

            return ditemukan;

        } catch (SQLException e) {
            System.out.println("Error cek Primary Key: " + e.getMessage());
            return false;
        }
    }

    public void simpan(String kode, String judul,
                       String genre, int stok, int tahun) {

        if (cekPrimaryKey(kode)) {
            System.out.println("Kode DVD sudah digunakan!");
            return;
        }

        String sql = "INSERT INTO dvd VALUES (?, ?, ?, ?, ?)";

        try {
            Connection conn = koneksi.getKoneksi();
            PreparedStatement ps = conn.prepareStatement(sql);

            ps.setString(1, kode);
            ps.setString(2, judul);
            ps.setString(3, genre);
            ps.setInt(4, stok);
            ps.setInt(5, tahun);

            ps.executeUpdate();

            System.out.println("Data DVD berhasil disimpan!");

            ps.close();

        } catch (SQLException e) {
            System.out.println("Gagal menyimpan: " + e.getMessage());
        }
    }

    public void tampil() {

        String sql = "SELECT * FROM dvd";

        try {
            Connection conn = koneksi.getKoneksi();
            Statement st = conn.createStatement();

            ResultSet rs = st.executeQuery(sql);

            while (rs.next()) {
                System.out.println("Kode DVD : " + rs.getString("kode_dvd"));
                System.out.println("Judul    : " + rs.getString("judul"));
                System.out.println("Genre    : " + rs.getString("genre"));
                System.out.println("Stok     : " + rs.getInt("stok"));
                System.out.println("Tahun    : " + rs.getInt("tahun"));
                System.out.println("----------------------------");
            }

            rs.close();
            st.close();

        } catch (SQLException e) {
            System.out.println("Gagal menampilkan: " + e.getMessage());
        }
    }
    public void ubah(String kode, String judul,
                     String genre, int stok, int tahun) {

        String sql = "UPDATE dvd SET judul=?, genre=?, stok=?, tahun=? "
                   + "WHERE kode_dvd=?";

        try {
            Connection conn = koneksi.getKoneksi();
            PreparedStatement ps = conn.prepareStatement(sql);

            ps.setString(1, judul);
            ps.setString(2, genre);
            ps.setInt(3, stok);
            ps.setInt(4, tahun);
            ps.setString(5, kode);

            int hasil = ps.executeUpdate();

            if (hasil > 0) {
                System.out.println("Data DVD berhasil diubah!");
            } else {
                System.out.println("Kode DVD tidak ditemukan!");
            }

            ps.close();

        } catch (SQLException e) {
            System.out.println("Gagal mengubah: " + e.getMessage());
        }
    }
    
    public void hapus(String kode) {

        String sql = "DELETE FROM dvd WHERE kode_dvd=?";

        try {
            Connection conn = koneksi.getKoneksi();
            PreparedStatement ps = conn.prepareStatement(sql);

            ps.setString(1, kode);

            int hasil = ps.executeUpdate();

            if (hasil > 0) {
                System.out.println("Data DVD berhasil dihapus!");
            } else {
                System.out.println("Kode DVD tidak ditemukan!");
            }

            ps.close();

        } catch (SQLException e) {
            System.out.println("Gagal menghapus: " + e.getMessage());
        }
    }

    void SimpanDVDPreparedstmt(String a0123, String squid_game, String horor, int i, String string) {
        throw new UnsupportedOperationException("Not supported yet."); // Generated from nbfs://nbhost/SystemFileSystem/Templates/Classes/Code/GeneratedMethodBody
    }
}
