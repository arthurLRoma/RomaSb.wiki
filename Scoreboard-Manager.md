package romaplugins.com;

import me.clip.placeholderapi.PlaceholderAPI;
import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.configuration.ConfigurationSection;
import org.bukkit.entity.Player;
import org.bukkit.scheduler.BukkitTask;
import org.bukkit.scoreboard.*;

import java.util.*;

public class ScoreboardManager {

    private final RomaSb plugin;
    private final Map<UUID, Scoreboard> activeBoards = new HashMap<>();
    private final Set<UUID> disabledPlayers = new HashSet<>(); // Jogadores que desativaram a SB
    private BukkitTask updateTask;
    private int tickCounter = 0; // Para controlar a animação

    public ScoreboardManager(RomaSb plugin) {
        this.plugin = plugin;
        startUpdateTask();
    }

    public void reloadAndRestart() {
        if (updateTask != null) updateTask.cancel();
        plugin.reloadConfig();

        // Mantém a preferência dos jogadores que desligaram a SB
        for (Player player : Bukkit.getOnlinePlayers()) {
            if (disabledPlayers.contains(player.getUniqueId())) {
                player.setScoreboard(Bukkit.getScoreboardManager().getMainScoreboard());
            } else {
                updateScoreboard(player);
            }
        }
        startUpdateTask();
    }

    public void toggle(Player player) {
        UUID uuid = player.getUniqueId();
        if (disabledPlayers.contains(uuid)) {
            disabledPlayers.remove(uuid);
            player.sendMessage("§aScoreboard ativada!");
        } else {
            disabledPlayers.add(uuid);
            player.setScoreboard(Bukkit.getScoreboardManager().getMainScoreboard());
            player.sendMessage("§cScoreboard desativada!");
        }
    }

    public boolean isEnabled(Player player) {
        return !disabledPlayers.contains(player.getUniqueId());
    }

    public void startUpdateTask() {
        // Rodamos a task na velocidade da animação (mais rápida)
        long animSpeed = plugin.getConfig().getLong("settings.animation-speed-ticks", 5L);

        updateTask = Bukkit.getScheduler().runTaskTimer(plugin, () -> {
            tickCounter++;
            for (Player player : Bukkit.getOnlinePlayers()) {
                if (isEnabled(player)) {
                    updateScoreboard(player);
                }
            }
        }, 0L, animSpeed);
    }

    private void updateScoreboard(Player player) {
        Scoreboard board = activeBoards.getOrDefault(player.getUniqueId(), createNewScoreboard(player));
        String worldName = player.getWorld().getName();

        // 1. Define o caminho do mundo (ou usa o default)
        String path = "worlds." + worldName;
        if (plugin.getConfig().getConfigurationSection(path) == null) {
            path = "worlds.default";
        }

        // 2. Lógica de Animação do Título
        List<String> titleFrames = plugin.getConfig().getStringList(path + ".title");
        if (!titleFrames.isEmpty()) {
            // O frame muda baseado no tickCounter
            String rawTitle = titleFrames.get((tickCounter) % titleFrames.size());
            Objective obj = board.getObjective(player.getName());
            if (obj != null) obj.setDisplayName(colorize(rawTitle));
        }

        // 3. Lógica das Linhas (Apenas atualiza se estiver no intervalo de update-interval)
        long updateInterval = plugin.getConfig().getLong("settings.update-interval-ticks", 20L);
        long animSpeed = plugin.getConfig().getLong("settings.animation-speed-ticks", 5L);

        // Sincroniza o update das linhas com o intervalo maior
        if ((tickCounter * animSpeed) % updateInterval == 0) {
            ConfigurationSection lineSection = plugin.getConfig().getConfigurationSection(path + ".lines");
            if (lineSection != null) {
                renderLines(player, board, lineSection);
            }
        }

        player.setScoreboard(board);
    }

    private void renderLines(Player player, Scoreboard board, ConfigurationSection section) {
        Map<String, Object> linesConfig = section.getValues(false);
        List<Map.Entry<String, Object>> orderedLines = new ArrayList<>(linesConfig.entrySet());

        // Ordena de 1 a 10 (Crescente)
        orderedLines.sort(Comparator.comparingInt(e -> {
            try { return Integer.parseInt(e.getKey()); } catch (Exception ex) { return 0; }
        }));

        int currentScore = orderedLines.size(); // O primeiro (linha 1) ganha o maior score
        Objective obj = board.getObjective(player.getName());

        for (Map.Entry<String, Object> entry : orderedLines) {
            String teamName = "line" + entry.getKey();
            String rawText = (String) entry.getValue();
            String processedText = setPlaceholders(player, rawText);

            // Garantir que a entrada da linha seja única usando cores invisíveis
            String secretEntry = ChatColor.values()[currentScore].toString() + ChatColor.RESET;

            Team team = board.getTeam(teamName);
            if (team == null) {
                team = board.registerNewTeam(teamName);
                team.addEntry(secretEntry);
            }

            // Aplicar texto e cores (Limite de 64 caracteres)
            String coloredText = colorize(processedText);
            if (coloredText.length() > 64) coloredText = coloredText.substring(0, 64);

            team.setPrefix(coloredText);
            obj.getScore(secretEntry).setScore(currentScore);

            currentScore--;
        }

        // Remove scores antigos se o novo mundo tiver menos linhas
        for (String entry : board.getEntries()) {
            if (board.getObjective(DisplaySlot.SIDEBAR).getScore(entry).getScore() > orderedLines.size()) {
                board.resetScores(entry);
            }
        }
    }

    private Scoreboard createNewScoreboard(Player player) {
        Scoreboard board = Bukkit.getScoreboardManager().getNewScoreboard();
        Objective objective = board.registerNewObjective(player.getName(), Criteria.DUMMY, "§6§lROMA");
        objective.setDisplaySlot(DisplaySlot.SIDEBAR);
        activeBoards.put(player.getUniqueId(), board);
        return board;
    }


    public void disableScoreboards() {
        for (Player player : Bukkit.getOnlinePlayers()) {
            player.setScoreboard(Bukkit.getScoreboardManager().getMainScoreboard());
        }
        activeBoards.clear();
    }

    private String setPlaceholders(Player player, String text) {
        String processed = text;
        if (Bukkit.getPluginManager().isPluginEnabled("PlaceholderAPI")) {
            processed = PlaceholderAPI.setPlaceholders(player, processed);
        }
        return processed.replace("%player_name%", player.getName())
                .replace("%player_world%", player.getWorld().getName())
                .replace("%server_online%", String.valueOf(Bukkit.getOnlinePlayers().size()));
    }

    String colorize(String text) {
        return ChatColor.translateAlternateColorCodes('&', text);
    }
}