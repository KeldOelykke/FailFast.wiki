[LongDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		long valueA = 0;
		try
		{
			if(checker.isLongDefault(this, valueA))
			{
				failer.failLongDefault(this, "valueA");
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
	public void testObjectDefaultFailMessage() {
		long valueA = 0;
		try
		{
			if(checker.isLongDefault(this, valueA))
			{
				failer.failLongDefault(this, "valueA", "Extra info goes here");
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
	public void testObjectNullNoFail() {
		Long referenceA = null;
		if(checker.isLongDefault(this, referenceA))
		{
			failer.failLongDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		long valueA = 1;
		if(checker.isLongDefault(this, valueA))
		{
			failer.failLongDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		long valueA = 1;
		checker.setLongDefault(valueA);
		try
		{
			if(checker.isLongDefault(this, valueA))
			{
				failer.failLongDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*LongDefaultTest.testObjectChangedDefaultFail: Long 'valueA'(1) is default(1).*

*LongDefaultTest.testObjectDefaultFailMessage: Long 'valueA'(0) is default(0). Extra info goes here.*

*LongDefaultTest.testObjectDefaultFailNoMessage: Long 'valueA'(0) is default(0).*