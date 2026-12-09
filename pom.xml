package io.github.kdevarasetty7.eaglerclientsniffer;

import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerQuitEvent;
import org.bukkit.plugin.java.JavaPlugin;
import org.bukkit.plugin.messaging.PluginMessageListener;

import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

public class ClientSniffer extends JavaPlugin implements Listener, PluginMessageListener {

    private final Map<UUID, String> brands = new ConcurrentHashMap<UUID, String>();

    @Override
    public void onEnable() {
        Bukkit.getPluginManager().registerEvents(this, this);
        getServer().getMessenger().registerIncomingPluginChannel(this, "MC|Brand", this);
        getLogger().info("EaglerClientSniffer enabled");
    }

    @Override
    public void onPluginMessageReceived(String channel, Player player, byte[] message) {
        String brand = readBrand(message);
        brands.put(player.getUniqueId(), brand);

        String type = classify(brand);
        getLogger().info(player.getName() + " -> brand='" + brand + "' type=" + type);

        String alert = ChatColor.GRAY + "[Sniffer] " + ChatColor.YELLOW + player.getName()
                + ChatColor.GRAY + " is using " + ChatColor.GREEN + type
                + ChatColor.DARK_GRAY + " (" + brand + ")";
        for (Player staff : Bukkit.getOnlinePlayers()) {
            if (staff.hasPermission("sniffer.use")) {
                staff.sendMessage(alert);
            }
        }
    }

    /** Turns the raw brand string into a friendly name. */
    private String classify(String brand) {
        String b = brand.toLowerCase();
        if (b.contains("eagler"))   return "Eaglercraft";
        if (b.equals("vanilla"))    return "Vanilla (Java)";
        if (b.contains("fml") || b.contains("forge")) return "Forge";
        if (b.contains("fabric"))   return "Fabric";
        if (b.contains("lunar"))    return "Lunar Client";
        if (b.contains("badlion"))  return "Badlion";
        if (b.contains("labymod"))  return "LabyMod";
        return "Unknown";
    }

    // Brand is a Minecraft string: VarInt length + UTF-8 bytes
    private String readBrand(byte[] data) {
        int i = 0, length = 0, shift = 0;
        while (i < data.length) {
            byte b = data[i++];
            length |= (b & 0x7F) << shift;
            if ((b & 0x80) == 0) break;
            shift += 7;
        }
        if (length <= 0 || i + length > data.length) {
            return new String(data, StandardCharsets.UTF_8).trim();
        }
        return new String(data, i, length, StandardCharsets.UTF_8);
    }

    private String getBrand(Player p) {
        String brand = brands.get(p.getUniqueId());
        return brand != null ? brand : "unknown";
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent e) {
        brands.remove(e.getPlayer().getUniqueId());
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (args.length == 0) {
            sender.sendMessage(ChatColor.RED + "Usage: /client <player|list|eagler>");
            return true;
        }

        if (args[0].equalsIgnoreCase("list") || args[0].equalsIgnoreCase("eagler")) {
            boolean onlyEagler = args[0].equalsIgnoreCase("eagler");
            sender.sendMessage(ChatColor.GOLD + (onlyEagler ? "--- Eaglercraft players ---" : "--- All clients ---"));
            for (Player p : Bukkit.getOnlinePlayers()) {
                String brand = getBrand(p);
                String type = classify(brand);
                if (onlyEagler && !type.equals("Eaglercraft")) continue;
                sender.sendMessage(ChatColor.YELLOW + p.getName() + ChatColor.GRAY + ": "
                        + ChatColor.GREEN + type + ChatColor.DARK_GRAY + " (" + brand + ")");
            }
            return true;
        }

        Player target = Bukkit.getPlayerExact(args[0]);
        if (target == null) {
            sender.sendMessage(ChatColor.RED + "Player not found.");
            return true;
        }
        String brand = getBrand(target);
        sender.sendMessage(ChatColor.YELLOW + target.getName() + ChatColor.GRAY + " is using: "
                + ChatColor.GREEN + classify(brand) + ChatColor.DARK_GRAY + " (" + brand + ")");
        return true;
    }
}
