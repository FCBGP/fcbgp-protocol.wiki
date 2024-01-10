Though this draft is not presented at IETF 118, these questions/suggestions still apply to this draft.

[Minutes IETF118: idr: Tue 12:00](https://datatracker.ietf.org/doc/minutes-118-idr-202311071200/)

# Framework of Forwarding Commitment BGP (15 mins)

> Keyur: As WG chair, suggest to present in SIDROPS also. As WG member,
you may think about decentralize this to solve different kinds of dos
attack. In term of scale and convergence performance, need to consider
router's CPU are different from computer CPUs.
>
> Jeff: The procedure in the draft is incomplete. Need to talk more about
what goes into the path attributes. This is close to SoBGP, while replay
and spoofing could be easier.
>
> Zhuotao: For the replay attack, plan to add timestamp. And think with
pathlet it still can secure the entire path.
>
> Jeff: Then it means you need to rely on the immediate upstream to tell
you the truth.
>
> Andrew: As operator without AD hat, have great concern about RIR based
route invalidation.
>
> Randy Bush: We are in the condition now with ROV, nobody complains about
serious breakage.
>
> Andrew: It does not mean it will not happen. Take a look at the number
of routes being signed in Africa and ask why.