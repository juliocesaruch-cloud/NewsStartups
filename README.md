import static spark.Spark.*;
import com.google.gson.*;
import java.util.*;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.nio.charset.StandardCharsets;

public class HealthApiJSON {

    static Map<String, Map<String, Object>> usuarios = new HashMap<>();
    static Gson gson = new Gson();

    public static void main(String[] args) {

        port(4567); // porta padrão Replit

        // Função para gerar hash SHA-256 (anonimização)
        java.util.function.Function<String, String> sha256 = (input) -> {
            try {
                MessageDigest md = MessageDigest.getInstance("SHA-256");
                byte[] hashed = md.digest(input.getBytes(StandardCharsets.UTF_8));
                StringBuilder sb = new StringBuilder();
                for (byte b : hashed) {
                    sb.append(String.format("%02x", b));
                }
                return sb.toString();
            } catch (NoSuchAlgorithmException e) {
                return Integer.toHexString(input.hashCode());
            }
        };

        // Cálculo IMC
        java.util.function.BiFunction<Double, Double, Double> calcularImc = (peso, altura) -> peso / (altura * altura);

        // Classificação IMC
        java.util.function.Function<Double, String> classificarImc = (imc) -> {
            if (imc < 18.5) return "Abaixo do peso";
            if (imc < 25) return "Peso normal";
            if (imc < 30) return "Sobrepeso";
            return "Obesidade";
        };

        // Recomendações
        java.util.function.BiFunction<Double, List<String>, List<String>> gerarRecomendacoes = (imc, sintomas) -> {
            List<String> recs = new ArrayList<>();
            String cat = classificarImc.apply(imc);

            switch (cat) {
                case "Abaixo do peso":
                    recs.add("Alimentação hipercalórica balanceada e acompanhamento nutricional.");
                    recs.add("Exercícios de resistência para ganho de massa muscular.");
                    break;
                case "Peso normal":
                    recs.add("Manter alimentação balanceada e exercícios regulares.");
                    break;
                case "Sobrepeso":
                    recs.add("Reduzir calorias vazias, aumentar atividade física.");
                    break;
                case "Obesidade":
                    recs.add("Procure acompanhamento médico e nutricional.");
                    break;
            }

            if (sintomas != null) {
                if (sintomas.contains("fadiga") || sintomas.contains("cansaço")) recs.add("Verificar sono e vitaminas.");
                if (sintomas.contains("dor") || sintomas.contains("dor nas costas")) recs.add("Avaliação fisioterapêutica.");
                if (sintomas.contains("náusea") || sintomas.contains("dor de estômago")) recs.add("Evitar refeições pesadas antes de exercício.");
            }
            recs.add("Manter hidratação adequada.");
            return recs;
        };

        // ===== ENDPOINTS =====

        // Registrar usuário (JSON POST)
        post("/register", (req, res) -> {
            Map<String, Object> body = gson.fromJson(req.body(), Map.class);
            String nome = (String) body.get("nome");
            String email = (String) body.get("email");
            double peso = ((Number) body.get("peso")).doubleValue();
            double altura = ((Number) body.get("altura")).doubleValue();

            String id = UUID.randomUUID().toString();

            Map<String, Object> data = new HashMap<>();
            data.put("anonId", sha256.apply(nome + "|" + email + "|" + System.currentTimeMillis()));
            data.put("weight", peso);
            data.put("height", altura);
            data.put("symptoms", new ArrayList<String>());

            usuarios.put(id, data);

            Map<String, Object> resp = new HashMap<>();
            double imc = calcularImc.apply(peso, altura);
            resp.put("id", id);
            resp.put("imc", imc);
            resp.put("classificacao", classificarImc.apply(imc));

            res.type("application/json");
            return gson.toJson(resp);
        });

        // Consultar usuário
        get("/user/:id", (req, res) -> {
            String id = req.params(":id");
            if (!usuarios.containsKey(id)) {
                res.status(404);
                return gson.toJson(Map.of("error", "ID não encontrado"));
            }
            res.type("application/json");
            return gson.toJson(usuarios.get(id));
        });

        // Adicionar sintoma (JSON POST)
        post("/user/:id/symptom", (req, res) -> {
            String id = req.params(":id");
            if (!usuarios.containsKey(id)) {
                res.status(404);
                return gson.toJson(Map.of("error", "ID não encontrado"));
            }
            Map<String, Object> body = gson.fromJson(req.body(), Map.class);
            String sintoma = ((String) body.get("sintoma")).toLowerCase();

            @SuppressWarnings("unchecked")
            List<String> sintomas = (List<String>) usuarios.get(id).get("symptoms");
            sintomas.add(sintoma);

            res.type("application/json");
            return gson.toJson(Map.of("message", "Sintoma adicionado", "sintomas", sintomas));
        });

        // Obter recomendações
        get("/user/:id/recommendations", (req, res) -> {
            String id = req.params(":id");
            if (!usuarios.containsKey(id)) {
                res.status(404);
                return gson.toJson(Map.of("error", "ID não encontrado"));
            }

            Map<String, Object> data = usuarios.get(id);
            double peso = (double) data.get("weight");
            double altura = (double) data.get("height");
            @SuppressWarnings("unchecked")
            List<String> sintomas = (List<String>) data.get("symptoms");

            double imc = calcularImc.apply(peso, altura);
            List<String> recs = gerarRecomendacoes.apply(imc, sintomas);

            Map<String, Object> resp = new HashMap<>();
            resp.put("imc", imc);
            resp.put("classificacao", classificarImc.apply(imc));
            resp.put("recomendacoes", recs);

            res.type("application/json");
            return gson.toJson(resp);
        });

        // Listar todos usuários (IDs apenas)
        get("/users", (req, res) -> {
            res.type("application/json");
            return gson.toJson(usuarios.keySet());
        });
    }
}
