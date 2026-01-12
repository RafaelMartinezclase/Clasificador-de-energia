def clasifica_energia_incidente(energy: float) -> str:
  #condicionales para clasificar la energia incidente
    if energy < 1.0:
        return "Case 1: Free electron response (Drude model) (Respuesta de electron libre - Modelo de Drude)"
    elif 1.0 <= energy < 100.0:
        return "Case 2: Interband transitions (Transiciones entre bandas)"
    elif 100.0 <= energy < 100000.0:  #100 eV a 100,000 eV (100 keV)
        return "Case 3: Photoelectric effect (Efecto fotoelectrico)"
    else:  #energia >= 100,000 eV (100 keV)
        return "Case 4: Compton scattering (Dispersion Compton)"

energy_user: float = float(input("Enter the incident energy value (eV): "))

#proceso de clasficacion
clasificacion: str = clasifica_energia_incidente(energy_user)

#mostramos resultados
print("\nResultados de " + str(energy_user) + " eV:")
print(clasificacion)

print("\ntabla de referencia:")
print("E < 1 eV:              Case 1 - Free electron response (Drude model) (Respuesta de electron libre)")
print("1 eV < E < 100 eV:     Case 2 - Interband transitions (Transiciones entre bandas)")
print("100 eV < E < 100 keV:  Case 3 - Photoelectric effect (Efecto fotoelectrico)")
print("E > 100 keV:           Case 4 - Compton scattering (Dispersion Compton)")
