# Zadanie 1

Zadaniem było odtworzenie konfiguracji opartej na poniższym rysunku na klastrze 3-węzłowym(segmenty aplikacji umieszczone na 'dodatkowych' węzłach).

![Schemat](img/sch.png)

Na początku stworzony został klaster za pomocą polecenia:
> ```minikube start --driver=docker --nodes=4 --cni=calico --memory=2048MB```

Dodatkowe węzły nazwane były:
`minikube-m02`, `minikube-m03` oraz `minikube-m04`. W celu przypisania odpowiednich obiektów do węzłów, dodane do nich zostały etykiety z kluczem `role` i odpowiednio wartościami: `frontend`, `backend` oraz `mysql`.

Przykład:
> ```kubectl label node minikube-m02 role=frontend```

Konfiguracja przestrzeni nazw - która powinna się odbyć przed wdrażaniem innych zdefiniowwanych elementów znajduje się w pliku:
> [**namespaces.yaml**](namespaces.yaml)

## Komponenty

Deployment'y oraz pod zostały wdrożone w oparciu o stworzone pliki konfiguracyjne w formacie *yaml*:
- [**frontend-d.yaml**](frontend-d.yaml)
- [**backend-d.yaml**](backend-d.yaml)
- [**mysql.yaml**](mysql.yaml)

### 1. [**frontend-d.yaml**](frontend-d.yaml)

Konfiguracja zakłada podstawową liczbę replik równą 3. Pody oparte są na obrazie *nginx* oraz mają udostępnione porty *80*. Deployment wdrożony jest w przestrzeni nazw `frontend` oraz osobnym węźle minikube.

Dodatkowo w odróżnieniu od innych konfiguracji *Deploymentu/Poda*, pod kluczem `resources` określone zostały zasoby pojedyńczego poda, których opis wymagany jest do stworzenia HPA dla tego *Deployment*'u. Przydzielone CPU to **0.1 CPU**, pamięć to **180Mi** z limitem **200Mi**.

![pody](img/f-d.png)

### 2. [**backend-d.yaml**](backend-d.yaml)

Konfiguracja zakłada pojedyńczego poda(1 replika). Pody jak w przypadku frontendowych, oparte są na obrazie *nginx* oraz udostępniają port 80. Deployment znajduje się w przestrzeni nazw `backend` razem z podem ***mysql***, ale na osobnym węźle minikube.

![pody](img/b-d.png)

### 3. [**mysql.yaml**](mysql.yaml)

Pod opary jest na obrazie *mysql* oraz udostępnia port 3306. Pod znajduje się w przestrzeni nazw `backend` ale znajduje się w osobnym węźle minikube.

![pody](img/s-d.png)

## Serwisy

Dla każdego komponentu(`frontend`, `backend`, `mysql`) utworzona została konfiguracja serwisu. Opisy serwisów znajdują się w plikach z dopiskiem *'-s'*:
- [**frontend-s.yaml**](frontend-s.yaml)
- [**backend-s.yaml**](backend-s.yaml)
- [**mysql-s.yaml**](mysql-s.yaml)

Serwis dla `frontend` jest typu NodePort przez co dodatkowo wymagał podania *nodePort*'a. Serwisy `backend` oraz `mysql` są typu ClusterIP.

Przypisanie serwisu oparte jest na etykiecie `app` z odpowiedniej dla każdego komponentu wartości.

## Polityki sieciowe

Każdy komponent posiada odpowiadającą mu politykę sieciową, znajdującą się w pliku z dopiskiem *'-policy'*:
- [**frontend-policy.yaml**](frontend-policy.yaml)
- [**backend-policy.yaml**](backend-policy.yaml)
- [**mysql-policy.yaml**](mysql-policy.yaml)

Każdy ruch sieciowy niezapisany w którejś z powyższych konfiguracji można uznać za zabroniony, ze względu na naturę działania polityk sieciowych.

### 1. [**frontend-policy.yaml**](frontend-policy.yaml)

Polityka określa 3 reguły:

- dostęp z pod'ów `backend` przez port 80
- dostęp z serwera api
- dostęp do pod'ów `backend` przez port 80

Źródła oraz cele ruchu sieciowego sprawdzane są w oparciu zarówno o przestrzeń nazw w której się znajdują, jak i etykietę(w przypadku `backend` - `app:backend`; dla api - `component:kube-apiserver`)

### 2. [**backend-policy.yaml**](backend-policy.yaml)

Polityka określa 3 reguły:

- dostęp z pod'ów `frontend` przez port 80
- dostęp do pod'a `mysql` przez port 3306
- dostęp do pod'ów `frontend` przez port 80

Podobnie jak w przypadku polityki `frontend` dozwolony ruch sieciowy jest oparty na przestrzeni nazw dla ruchu z `frontend`'em oraz na etykietach klucza `app`.

### 3. [**mysql-policy.yaml**](mysql-policy.yaml)

Polityka określa tylko jedną regułę. Jedyny dozwolony ruch sieciowy do *Ingress* z pod'ów `backend` oraz tylko przez port **3306**.

## Zasoby przestrzeni nazw

Limity zużycia zasobów zostały określone w plikach z dopiskiem *'-limits'*:
- [**frontend-limits.yaml**](frontend-limits.yaml)
- [**backend-limits.yaml**](backend-limits.yaml)

Oba pliki zawierają twarde reguły typu *ResourceQuota*.

### [**frontend-limits.yaml**](frontend-limits.yaml)

Limit dla przestrzeni `frontend` został określony jako:
> `1000m CPU` - 0.1CPU * 10

> `1840Mi` - 184Mb * 10

> `Pods 10`

### [**backend-limits.yaml**](backend-limits.yaml)

Limit dla przestrzeni `backend` został określony jako:
> `1000m CPU` - 0.33 CPU * 3

> `768Mi` - 256Mb * 3

> `Pods 3`

Maksymalna pamięć została zmniejszona względem limitu opisanego w zadaniu ze względu na niski limit pamięci maszyny macierzystej.

## Autoscaler `frontend`

Konfiguracja HPA dla *Deployment*'u `frontend` zapisana jest w pliku [**frontend-hpa.yaml**](frontend-hpa.yaml)

Minimalna ilość replik określona została jako 3 - domyślna ilość replik zapisana w konfiguracji *Deploymentu*.

Ilość maksymalna wynosi 10 - tyle samo co w konfiguracji 'limitów'.

Średnie zużycie które daje podstawę do stworzenia nowego poda to: 
- CPU - `15%`
- RAM - `75%`

## Test autoscalera

Po wdrożeniu wcześniejszych plików, w 4 nowych terminalach, wywołane zostało polecenie:

```kubectl exec -it -n backend <nazwa poda> -- /bin/bash```

a następnie w konsoli poda wydane zostało polecenie:

```while sleep 0.01; do curl -s http://fronted-service.frontend.svc.cluster.local; done```

które powodowało sztuczny ruch.

### Screenshoty:

***Terminale 'testowe'***
![Terminale](img/prawdziwyddos.png)

***Skalowanie Deploymentu pod wpływem ruchu***
`kubectl get -n frontend hpa`
![Efekt ruchu](img/efekt.png)

***Lista podów po skalowaniu***
`kubectl top pods -n frontend`
![Pody](img/dowod2.png)

## Reprodukowanie

Aby uzyskać tą samą konfigurację na własnym sprzęcie należy:

- rozpocząć *minikube*'a poleceniem z początku
- włączyć serwer metryk jeżeli nie jest włączony
- zaimplementować [**namespaces.yaml**](namespaces.yaml)
- zaimplementować pliki **\*-d.yaml** oraz **mysql.yaml**
- zaimplementować pliki **\*-s.yaml**
- zaimplementować pliki **\*-policy.yaml**
- zaimplementować pliki **\*-limits.yaml**
- zaimplementować plik **frontend-hpa.yaml**

## Pytania

### 1.

Aktualizacja `frontendu` pod kontrolą *HPA* jest jak najbardziej możliwe.

Ze strony [https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

> Kubernetes lets you perform a rolling update on a Deployment. In that case, the Deployment manages the underlying ReplicaSets for you. When you configure autoscaling for a Deployment, you bind a HorizontalPodAutoscaler to a single Deployment. The HorizontalPodAutoscaler manages the replicas field of the Deployment. The deployment controller is responsible for setting the replicas of the underlying ReplicaSets so that they add up to a suitable number during the rollout and also afterwards.

Wynika tekstu wynika że, podczas wykonywania *RollingUpdate* Deploymentu to HPA staje się wtedy odpowiedzialny za zarządzanie replikami podczas jeżeli jest już odpowiedzialny za ten Deployment.

### 2.

Aby uzyskać żądane właściwości *RollingUpdate* należy dodać następujące zmiany w [**frontend-d.yaml**](frontend-d.yaml)(konfiguracja HPA nie wymaga zmiany) pod kluczem `spec`:

```
strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
```

Wartość `maxUnavailable` równa 1 zapewnia że nawet przy minimalnej liczbie pod'ów(3) conajmniej 2 'działające' pody.

Zmiana konfiguracji HPA przy takim ustawieniu aktualizacji nie jest wymagana, ponieważ niejako tylko 'zarządza' Deployment'em i nie ingeruje 'aktywnie' w proces aktualizacji aplikacji. W przypadku gdy wartości `maxUnavailable` lub `maxSurge` wykraczałyby poza granice ustalonew w HPA, wymagana byłaby jego edycja.

Zmodyfikowany **frontend-d.yaml**(właściwy plik pozostaje bez strategii aktualizacji):

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
  namespace: frontend
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      nodeSelector:
        role: frontend
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 180Mi
          limits:
            cpu: 100m
            memory: 200Mi
```