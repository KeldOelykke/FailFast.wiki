[UuidSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		UUID referenceA = null;
		UUID referenceB = null;
		try
		{
			if(checker.isUuidSame(this, referenceA, referenceB))
			{
				failer.failUuidSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailMessage() {
		UUID referenceA = UUID.randomUUID();
		UUID referenceB = referenceA;
		try
		{
			if(checker.isUuidSame(this, referenceA, referenceB))
			{
				failer.failUuidSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectSameNoFail() {
		UUID referenceA = new UUID(1,2);
		UUID referenceB = new UUID(1,2); // A & B not same reference, but they are equals 
		if(checker.isUuidSame(this, referenceA, referenceB))
		{
			failer.failUuidSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidSameTest.testObjectSameFailNoMessage: UUID 'referenceA'(null) is same as UUID 'referenceB'(null).*

*UuidSameTest.testObjectSameFailMessage: UUID 'referenceA'(1e428692-a653-40db-9048-e22b3231e455) is same as UUID 'referenceB'(1e428692-a653-40db-9048-e22b3231e455). Extra info goes here.*
