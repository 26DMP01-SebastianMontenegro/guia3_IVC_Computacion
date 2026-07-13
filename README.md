import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class VentanaPrincipal extends javax.swing.JFrame {

    // Componentes visuales que pondremos en la interfaz
    private JLabel lblNombre;
    private JLabel lblImagen;
    private JTextArea txtInfo;
    private JMenuBar menuBar;

    public VentanaPrincipal() {
        // Configuración básica de la ventana (Punto 9)
        setTitle("Tarea - Componentes del PC");
        setSize(500, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null); // Centrar ventana
        setLayout(new BorderLayout(10, 10));

        // 1. Crear elementos de la interfaz para mostrar datos (Punto 5)
        lblNombre = new JLabel("Seleccione un componente del menú", SwingConstants.CENTER);
        lblNombre.setFont(new Font("Arial", Font.BOLD, 18));
        add(lblNombre, BorderLayout.NORTH);

        lblImagen = new JLabel("", SwingConstants.CENTER);
        lblImagen.setBorder(BorderFactory.createLineBorder(Color.LIGHT_GRAY));
        add(lblImagen, BorderLayout.CENTER);

        txtInfo = new JTextArea(6, 30);
        txtInfo.setEditable(false);
        txtInfo.setLineWrap(true);
        txtInfo.setWrapStyleWord(true);
        JScrollPane scrollPane = new JScrollPane(txtInfo);
        add(scrollPane, BorderLayout.SOUTH);

        // 2. Crear la barra de menú (Punto 2)
        menuBar = new JMenuBar();

        // Menú Archivo (Punto 3)
        JMenu menuArchivo = new JMenu("Archivo");
        JMenuItem itemAbrir = new JMenuItem("Abrir");
        JMenuItem itemGuardar = new JMenuItem("Guardar");
        JMenuItem itemSalir = new JMenuItem("Salir");
        
        menuArchivo.add(itemAbrir);
        menuArchivo.add(itemGuardar);
        menuArchivo.add(itemSalir);

        // Menú Componentes del PC (Punto 4)
        JMenu menuComponentes = new JMenu("Componentes del PC");
        String[] componentes = {
            "Motherboard", "Procesador", "Memoria RAM", "Disco Duro (HDD)", 
            "Unidad SSD", "Fuente de Poder", "Tarjeta de Video (GPU)", "Tarjeta de Red", 
            "Cooler del Procesador", "Ventilador del Gabinete", "Tarjeta de Sonido", 
            "Batería CMOS", "Cable SATA", "Cable de Alimentación", "BIOS / UEFI"
        };

        // Menú Ayuda (Punto 6)
        JMenu menuAyuda = new JMenu("Ayuda");
        JMenuItem itemAcerca = new JMenuItem("Acerca del programa");
        JMenuItem itemCreditos = new JMenuItem("Créditos");
        menuAyuda.add(itemAcerca);
        menuAyuda.add(itemCreditos);

        // Agregar menús a la barra
        menuBar.add(menuArchivo);
        menuBar.add(menuComponentes);
        menuBar.add(menuAyuda);
        setJMenuBar(menuBar);

        // --- EVENTOS (ACCIONES DE LOS MENÚS) ---

        // Eventos de Archivo usando JOptionPane (Punto 7)
        itemAbrir.addActionListener(e -> JOptionPane.showMessageDialog(this, "Abriendo archivo...", "Archivo", JOptionPane.INFORMATION_MESSAGE));
        itemGuardar.addActionListener(e -> JOptionPane.showMessageDialog(this, "Progreso guardado exitosamente.", "Archivo", JOptionPane.INFORMATION_MESSAGE));
        itemSalir.addActionListener(e -> {
            JOptionPane.showMessageDialog(this, "Cerrando la aplicación.", "Salir", JOptionPane.WARNING_MESSAGE);
            System.exit(0);
        });

        // Eventos de Ayuda
        itemAcerca.addActionListener(e -> JOptionPane.showMessageDialog(this, "Este programa muestra información interactiva sobre hardware.", "Acerca de", JOptionPane.INFORMATION_MESSAGE));
        itemCreditos.addActionListener(e -> JOptionPane.showMessageDialog(this, "Desarrollado por: [Tu Nombre]\nGrado: 4to Bachillerato", "Créditos", JOptionPane.INFORMATION_MESSAGE));

        // Eventos dinámicos para cada Componente de PC (Punto 4 y 5)
        for (String comp : componentes) {
            JMenuItem item = new JMenuItem(comp);
            item.addActionListener(new ActionListener() {
                @Override
                public void actionPerformed(ActionEvent e) {
                    mostrarDatosComponente(comp);
                }
            });
            menuComponentes.add(item);
        }
    }

    // Método para cambiar el texto y la imagen según lo seleccionado
    private void mostrarDatosComponente(String nombre) {
        lblNombre.setText(nombre);
        
        String concepto = "";
        String funcion = "";
        String nombreImagen = "";

        // Definimos la información básica de cada uno de manera sencilla
        switch (nombre) {
            case "Motherboard":
                concepto = "La tarjeta madre es la placa de circuito impreso principal del computador.";
                funcion = "Interconectar todos los componentes del sistema (CPU, RAM, almacenamiento, etc.).";
                nombreImagen = "motherboard.png";
                break;
            case "Procesador":
                concepto = "La Unidad Central de Procesamiento (CPU), el 'cerebro' del PC.";
                funcion = "Interpretar instrucciones y procesar los datos de los programas.";
                nombreImagen = "procesador.png";
                break;
            case "Memoria RAM":
                concepto = "Memoria de acceso aleatorio y volátil.";
                funcion = "Almacenar temporalmente los datos de los programas en ejecución.";
                nombreImagen = "ram.png";
                break;
            case "Disco Duro (HDD)":
                concepto = "Dispositivo de almacenamiento magnético no volátil.";
                funcion = "Guardar grandes volúmenes de datos y el sistema operativo de forma permanente.";
                nombreImagen = "hdd.png";
                break;
            case "Unidad SSD":
                concepto = "Dispositivo de almacenamiento de estado sólido mediante memoria flash.";
                funcion = "Almacenar datos a velocidades mucho más altas que un disco duro mecánico.";
                nombreImagen = "ssd.png";
                break;
            default:
                // Texto genérico por si no se configuran todos en el ejemplo
                concepto = "Componente esencial del computador.";
                funcion = "Permitir el correcto funcionamiento del ecosistema del PC.";
                nombreImagen = "generico.png";
                break;
        }

        // Mostrar el Concepto y Función Principal en el JTextArea (Punto 5)
        txtInfo.setText("CONCEPTO:\n" + concepto + "\n\nFUNCIÓN PRINCIPAL:\n" + funcion);

        // Cargar imagen desde la carpeta 'imágenes' (Punto 5 y 8)
        try {
            ImageIcon icon = new ImageIcon("imágenes/" + nombreImagen);
            // Redimensionar la imagen para que se ajuste bien (ej. 150x150 píxeles)
            Image img = icon.getImage().getScaledInstance(150, 150, Image.SCALE_SMOOTH);
            lblImagen.setIcon(new ImageIcon(img));
        } catch (Exception ex) {
            lblImagen.setIcon(null);
            lblImagen.setText("[Imagen no encontrada]");
        }
    }

    public static void main(String args[]) {
        // Ejecutar la ventana
        java.awt.EventQueue.invokeLater(() -> {
            new VentanaPrincipal().setVisible(true);
        });
    }
}
