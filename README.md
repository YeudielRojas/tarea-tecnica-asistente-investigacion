# Tarea técnica - Asistente de Investigación Modelación Geoespacial

Dentro de este repositorio se encuentra el Modelo DICEModel.jl clonado junto con el código hecho para lograr los objetivos de la tarea técnica así como sus resultados.

## Código reproducible

```julia
using Pkg
Pkg.activate(@__DIR__)
# Pkg.add(["DICEModel","Plots"])
using DICEModel, Plots

# ---- Simulación base ----
res_altdam    = run_dice_scenario("altdam")

# ---- Simulación modificada ----

# Trayectoría modificada
# Función
tidx = 1:81
miuup = @. min( 0.05 + 0.03*(tidx-1) - 0.01*(tidx-5), 1.00) 

# Restricción de temperatura
res_mod = run_dice(miuup = miuup, bounds = Dict("TATM"=>("<=",2.5))) 

# ---- Gráficas ----
times = res_altdam.times

anios = 2020:5:2070

etiquetas_anios = 2020:10:2070

# Emisiones de CO2
plot(anios,res_altdam.ECO2[1:11],ylim=(0,70), xlim=(2019, 2071), title="Emisiones de CO2",ylabel="GtCO₂/año",label="Daño Alternativo", colour=:red, linestyle=:dash, xticks=etiquetas_anios)
plot!(anios,res_mod.ECO2[1:11], label="T < 2.5 °C", colour=:goldenrod3, markershape=:circle, markercolor=:goldenrod3)
savefig("assets/1_emisiones.png")

# Precio de carbono
plot(anios,res_altdam.CPRICE_R[1:11],ylim=(0,450), xlim=(2019, 2071), title="Precio de carbono",ylabel="2019\$ / t tCO₂",label="Daño Alternativo", colour=:red, linestyle=:dash, xticks=etiquetas_anios)
plot!(anios,res_mod.CPRICE_R[1:11], label="T < 2.5 °C", colour=:goldenrod3, markershape=:circle, markercolor=:goldenrod3)
savefig("assets/2_precio_carbono.png")

# Daños
plot(anios,res_altdam.DAMAGES[1:11],ylim=(0,20), xlim=(2019, 2071), title="Daños",ylabel=" t 2019\$ / año",label="Daño Alternativo", colour=:red, linestyle=:dash, xticks=etiquetas_anios)
plot!(anios,res_mod.DAMAGES[1:11], label="T < 2.5 °C", colour=:goldenrod3, markershape=:circle, markercolor=:goldenrod3)
savefig("assets/3_danos.png")

println("Ejecución Completa")
```
## Gráficas

<img src="assets/1_emisiones.png" width="400"/> <img src="assets/2_precio_carbono.png" width="400"/> <img src="assets/3_danos.png" width="400"/>


