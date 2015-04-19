[IntegerGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerGreaterTest.java):


	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		int valueA = 125;
		int valueB = 124;
		try
		{
			if(checker.isIntegerGreater(this, valueA, valueB))
			{
				failer.failIntegerGreater(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		int valueA = 125;
		int valueB = 124;
		try
		{
			if(checker.isIntegerGreater(this, valueA, valueB))
			{
				failer.failIntegerGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		int valueA = 122;
		int valueB = 123;
		if(checker.isIntegerGreater(this, valueA, valueB))
		{
			failer.failIntegerGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerGreaterTest.testComparableGreaterFailMessage: Integer 'valueA'(125) is greater than Integer 'valueB'(124). Extra info goes here.*

*IntegerGreaterTest.testComparableGreaterFailNoMessage: Integer 'valueA'(125) is greater than Integer 'valueB'(124).*